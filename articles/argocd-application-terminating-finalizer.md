# [GitOps] Argo CD Application 삭제 멈춤(Terminating) 해결: Finalizer, cascade/prune 정책, 고아 리소스 안전 정리

Argo CD에서 Application을 삭제했는데 목록에서 사라지지 않고 삭제 중 상태로 남는 경우가 있습니다. `argocd app delete`는 "deleted" 메시지를 냈는데 `kubectl get application`에는 오브젝트가 그대로이고, UI에는 Deleting 표시가 계속 도는 상황입니다. 이 상태에서 같은 삭제 명령을 반복하거나 `kubectl delete`를 한 번 더 실행해도 대개 아무 일도 일어나지 않습니다. 오브젝트에 붙은 finalizer가 남아 있는데, 그 finalizer를 처리할 컨트롤러가 진행하지 못하고 있기 때문입니다.

원인은 한 가지가 아닙니다. 삭제 확인(`Delete=confirm`, `Prune=confirm`)을 기다리는 경우, PreDelete hook이 실패한 경우, 관리 리소스 하나가 자기 finalizer에 붙잡혀 있는 경우, 컨트롤러가 목적지 클러스터에 접근하지 못하는 경우, 심지어 컨트롤러가 그 Application을 아예 처리하지 않는 경우까지 있습니다. 그리고 `Prune=false`, `Delete=false`, `--cascade=orphan`, `resources-finalizer`는 이름이 비슷하지만 서로 다른 계층에서 다른 일을 합니다. 이 구분을 틀리면 멈춘 삭제를 풀다가 리소스를 통째로 잃거나, 반대로 지워야 할 리소스를 클러스터에 방치하게 됩니다.

본 아티클에서는 Argo CD v3.6.7 기준으로 Application 삭제가 finalizer를 통해 어떤 순서로 진행되는지, 어느 지점에서 멈출 수 있는지, 멈춘 삭제를 안전하게 끝내거나 되돌리는 방법, cascade와 prune 정책의 차이, 삭제 후 남은 고아 리소스를 안전하게 정리하는 절차를 분석합니다.

이 글의 근거는 2027-01-02에 확인한 Argo CD 공식 문서(stable)와 v3.6.7(2026-12-15 릴리스, 최신 안정판) 태그의 소스(`controller/appcontroller.go`, `controller/state.go`, `controller/sort_delete.go`, `controller/hook.go`, `server/application/application.go`, `pkg/apis/application/v1alpha1/application_defaults.go`, `pkg/apis/application/v1alpha1/types.go`, `gitops-engine/pkg/sync/sync_context.go`, `cmd/argocd/commands/app.go`, `common/common.go`), 그리고 Kubernetes 공식 문서(Finalizers, Garbage Collection, Cascading Deletion, Namespaces)입니다. 필자가 별도 클러스터를 띄워 삭제 멈춤을 재현하거나 소요 시간을 측정한 결과는 없으며, 본문의 로그 문구와 명령 출력은 소스에 있는 형식과 기본값을 기준으로 한 설명용 예시입니다.

---

## 1. 삭제가 멈춘 Application에서 먼저 읽을 세 가지

### 1.1 삭제 요청 뒤 오브젝트에 남는 것

Kubernetes에서 오브젝트를 삭제하면 API 서버는 곧바로 지우지 않습니다. `metadata.finalizers`가 비어 있지 않으면 세 가지를 합니다(Kubernetes Finalizers 문서).

- `metadata.deletionTimestamp`에 삭제 요청 시각을 기록합니다.
- `metadata.finalizers`가 비워질 때까지 오브젝트를 제거하지 않고 유지합니다.
- 삭제 요청에 HTTP 202(Accepted)를 돌려줍니다.

그래서 "삭제가 멈췄다"는 것은 정확히 말하면 **오브젝트에 deletionTimestamp는 붙었는데 finalizers가 비워지지 않은 상태**입니다. 이 상태에서는 다음 규칙도 함께 적용됩니다.

| 규칙 | 내용 | 실무에서의 의미 |
| --- | --- | --- |
| finalizer는 뺄 수만 있다 | 삭제가 시작된 오브젝트에는 새 finalizer를 추가할 수 없고, 기존 항목만 제거할 수 있습니다 | 이미 삭제 중인 앱에 `argocd app delete --cascade`를 다시 쳐도 cascade finalizer가 새로 붙지 않습니다 |
| deletionTimestamp는 고칠 수 없다 | 한 번 붙으면 변경할 수 없습니다 | 삭제를 취소해 원래 상태로 되돌리는 방법은 없습니다 |
| 되살릴 수 없다 | 같은 오브젝트를 살려내려면 삭제 후 같은 이름으로 다시 만들어야 합니다 | 삭제를 접으려면 "앱 오브젝트만 사라지게 하고 리소스는 남긴다"는 쪽으로 선택해야 합니다 |
| finalizers가 비면 자동 삭제 | 목록이 비워지는 순간 API 서버가 오브젝트를 지웁니다 | finalizer를 떼는 patch 한 번으로 오브젝트가 순간 사라질 수 있습니다 |

Argo CD UI는 삭제가 끝나지 않은 Application을 `Deleting` 상태로 보여 줍니다. "Terminating"이라는 표현은 이 deletionTimestamp가 붙은 채 남은 상태를 운영에서 부르는 말로 이해하면 됩니다. 어느 쪽이든 화면의 상태 문구보다 `metadata.deletionTimestamp`와 `metadata.finalizers` 값을 직접 보는 것이 정확합니다.

### 1.2 Argo CD가 Application에 쓰는 finalizer들

Application 오브젝트에 붙는 finalizer는 전부 Argo CD 것이 아닙니다. Argo CD v3.6.7 소스(`application_defaults.go`)에 정의된 이름은 다음 다섯 가지(와 단계별 `/cleanup` 변형)입니다.

| finalizer | 붙는 시점 | 하는 일 |
| --- | --- | --- |
| `resources-finalizer.argocd.argoproj.io` | `argocd app delete`의 cascade 삭제, 매니페스트에 직접 선언, ApplicationSet이 템플릿을 렌더링할 때(`preserveResourcesOnDeletion`이 거짓일 때) | 관리 리소스를 cascade 삭제합니다. 기본 전파 정책은 foreground입니다 |
| `resources-finalizer.argocd.argoproj.io/foreground` | `argocd app delete --propagation-policy foreground`를 명시했을 때 | foreground 전파 정책으로 cascade 삭제합니다 |
| `resources-finalizer.argocd.argoproj.io/background` | `--propagation-policy background`를 명시했거나 매니페스트에 직접 선언했을 때 | background 전파 정책으로 cascade 삭제합니다 |
| `pre-delete-finalizer.argocd.argoproj.io`(+ `/cleanup`) | 매니페스트에 `PreDelete` hook이 있으면 컨트롤러가 리컨실리 중에 자동으로 추가합니다 | PreDelete hook을 실행하고 hook 리소스를 정리합니다 |
| `post-delete-finalizer.argocd.argoproj.io`(+ `/cleanup`) | 매니페스트에 `PostDelete` hook이 있으면 컨트롤러가 리컨실리 중에 자동으로 추가합니다 | 리소스 삭제 뒤 PostDelete hook을 실행하고 정리합니다 |

소스에서 확인해야 할 동작이 두 가지 있습니다.

- `CascadedDeletion()`은 위 전파 정책 finalizer 세 가지 중 **하나라도** 있으면 참입니다.
- `GetPropagationPolicy()`는 `metadata.finalizers` 배열을 앞에서부터 훑어 **처음 만난 전파 정책 finalizer**를 반환합니다. plain, `/foreground`, `/background`가 섞여 있으면 배열 순서가 정책을 결정합니다. 그래서 정책 finalizer를 손으로 여러 개 붙이지 말고 하나만 두는 편이 안전합니다.

그리고 앱을 만들 때 이 finalizer들이 자동으로 붙는 것은 아닙니다. UI의 Application 생성 화면에는 `Set Deletion Finalizer` 체크박스가 따로 있고, CLI의 `argocd app delete`는 cascade 삭제를 요청할 때 비로소 finalizer를 패치합니다. Git 매니페스트에 `metadata.finalizers`를 적어 두면 GitOps 방식으로 같은 효과를 낼 수 있습니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-api
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/example/shop-manifests.git
    targetRevision: main
    path: apps/shop-api
  destination:
    server: https://kubernetes.default.svc
    namespace: shop
```

### 1.3 삭제 중인 앱에서 읽어야 할 필드

삭제가 멈춘 앱을 만났을 때 Application 오브젝트에서 먼저 읽을 값은 다음 네 가지입니다.

| 필드 | 읽는 이유 | 이상 신호 |
| --- | --- | --- |
| `metadata.deletionTimestamp` | 삭제 요청이 실제로 접수됐는지 확인합니다 | 값이 없으면 삭제 요청 자체가 오브젝트에 닿지 않았습니다 |
| `metadata.finalizers` | 누가 아직 오브젝트를 붙잡고 있는지 확인합니다 | Argo CD 이름이 아닌 finalizer가 섞여 있으면 외부 컨트롤러가 원인일 수 있습니다 |
| `status.conditions[]` | 컨트롤러가 오류를 만났는지 확인합니다 | `DeletionError`가 있으면 메시지에 원인이 그대로 적힙니다 |
| `status.resources[]` | 앱이 관리한다고 알고 있는 리소스 목록을 확인합니다 | 목록과 실제 클러스터 리소스를 대조해 남은 것을 찾습니다 |

```bash
APP=shop-api
NS=argocd

# 1) 삭제 시각과 남은 finalizer
kubectl get application "$APP" -n "$NS" \
  -o jsonpath='{.metadata.deletionTimestamp}{"\n"}{.metadata.finalizers}{"\n"}'

# 2) 컨트롤러가 남긴 DeletionError 조건
kubectl get application "$APP" -n "$NS" \
  -o jsonpath='{range .status.conditions[*]}{.type}: {.message}{"\n"}{end}'
```

여기서 `status.conditions`에 `DeletionError`가 보이면 컨트롤러가 무언가 실패했다는 뜻이고, 조건이 비어 있는데도 삭제가 진행되지 않는다면 컨트롤러가 **실패 없이 대기 중**이거나 **컨트롤러가 이 앱을 처리하지 않고 있다**는 뜻입니다. 이 구분이 3장과 5장의 출발점입니다.

---

## 2. Argo CD는 Application을 어떤 순서로 지우는가

### 2.1 `argocd app delete`가 API 서버에서 하는 일

`argocd app delete` 명령은 Application API 서버의 Delete RPC를 호출합니다(`server/application/application.go`의 `Server.Delete`). CLI는 `--cascade`와 `--propagation-policy` 플래그를 사용자가 **명시적으로 지정했을 때만** 요청에 실어 보냅니다. 그래서 플래그를 생략한 `argocd app delete shop-api`는 cascade 값과 전파 정책 값을 비운 요청이 됩니다.

서버는 요청을 받으면 다음 순서로 처리합니다.

- cascade 값이 비었거나 참이면: 전파 정책을 검증하고 finalizer를 정합니다. 정책 값이 비면 `resources-finalizer.argocd.argoproj.io`, `foreground`면 `/foreground`, `background`면 `/background`입니다. 그 finalizer가 아직 없고 **오브젝트가 이미 삭제 중이 아니면** 추가하는 패치를 보냅니다.
- cascade 값이 거짓이면: 전파 정책을 함께 보낸 경우 `InvalidArgument`로 거절합니다. 앱에 전파 정책 finalizer가 있으면 세 가지를 모두 제거하는 패치를 보냅니다. PreDelete와 PostDelete hook finalizer는 이때 제거되지 않습니다.
- 마지막으로 Application을 DELETE 합니다. finalizer가 붙어 있으면 API 서버는 deletionTimestamp만 기록하고 요청을 수락합니다.

이미 `deletionTimestamp`가 붙은 앱에 대해서는 finalizer를 추가하는 패치를 건너뜁니다. Kubernetes가 삭제 중인 오브젝트에 finalizer를 추가하는 것을 허용하지 않기 때문입니다. 소스 주석에는 호출자가 cascade 삭제를 재시도하는 경우를 위해 Delete 호출만은 그대로 보낸다고 적혀 있습니다.

### 2.2 컨트롤러의 `finalizeApplicationDeletion` 단계

API 서버가 삭제 요청을 수락하면 application-controller가 그 앱을 작업 큐에서 꺼내 `finalizeApplicationDeletion`을 실행합니다(`controller/appcontroller.go`). 이 함수는 매 리컨실리마다 한 단계씩 진행하고, 아직 끝나지 않았으면 오류 없이 반환해 다음 기회를 기다립니다. 전체 흐름은 다음 표와 같습니다.

| 순서 | 컨트롤러가 하는 일 | 실패하거나 대기하는 조건 | 오류 조건 `DeletionError` |
| --- | --- | --- | --- |
| 1 | API에서 앱을 최신 상태로 다시 읽습니다 | 앱이 없으면 캐시를 지우고 종료 | 없음 |
| 2 | 앱이 속한 AppProject를 조회합니다 | 프로젝트가 없거나 조회 실패 | 생김 |
| 3 | 목적지 클러스터를 찾습니다 | 클러스터 정의 자체를 찾지 못하면 전파 정책 finalizer와 hook finalizer를 모두 떼고 종료합니다. 리소스는 손대지 않습니다 | 없음 |
| 4 | 목적지 클러스터 접속 설정과 impersonation을 준비합니다 | REST 설정 생성 실패 | 생김 |
| 5 | PreDelete finalizer가 있으면 PreDelete hook을 실행합니다 | hook이 아직 Healthy가 아니면 대기하고, 완료되면 finalizer를 떼고 다음 리컨실리로 넘깁니다 | hook 실행 실패 시 생김 |
| 6 | cascade finalizer가 있으면 관리 리소스를 수집해 삭제합니다 | 삭제 중인 리소스가 있거나 남은 리소스가 있으면 대기, 삭제 확인이 필요하면 승인 때까지 대기 | 리소스 수집이나 삭제 호출 실패 시 생김 |
| 7 | cascade가 아니고 PostDelete finalizer가 있으면 PostDelete hook을 실행합니다 | hook 완료 전까지 대기 | hook 실행 실패 시 생김 |
| 8 | hook 리소스 정리(`/cleanup`) finalizer를 처리합니다 | 정리 완료 전까지 대기 | 정리 실패 시 생김 |
| 9 | 캐시를 정리합니다. 모든 Argo CD finalizer가 빠지면 API 서버가 Application을 삭제합니다 | 없음 | 없음 |

3번 단계가 운영에서 자주 오해를 만드는 지점입니다. 목적지 클러스터가 Argo CD의 cluster 목록에서 사라졌다면 컨트롤러는 리소스를 지우지 않고 **finalizer만 떼어 앱을 없앱니다**. 반대로 클러스터 정의는 있는데 접속이 안 되는 경우에는 6번 단계의 라이브 오브젝트 수집이 실패해 `DeletionError`가 남고 앱이 붙잡힙니다. 같은 "클러스터 문제"라도 삭제 결과가 정반대입니다.

### 2.3 리소스는 sync wave 역순으로, 한 번에 한 wave씩 지운다

cascade 삭제에서는 앱이 관리하는 라이브 오브젝트 중 삭제 대상만 골라 `FilterObjectsForDeletion`을 거칩니다(`controller/sort_delete.go`). 이 함수는 `argocd.argoproj.io/sync-wave` 주석의 값으로 정렬한 뒤 **가장 높은 wave 하나만** 남깁니다.

```text
삭제 순서 (wave 값이 큰 것부터)
wave 10 : 마이그레이션 Job, 마지막 초기화 작업
wave 5  : Deployment, StatefulSet
wave 0  : Service, ConfigMap, Secret
wave -1 : Namespace
```

그래서 Argo CD는 의존 관계가 높은 리소스부터 먼저 지우고, 그 wave가 모두 사라진 것을 확인한 다음에야 낮은 wave를 지웁니다. 반면에 낮은 wave의 리소스는 아직 손도 대지 않은 상태로 남아 있습니다. "Namespace가 먼저 지워지지 않아서 멈췄다"가 아니라 "높은 wave의 무언가가 지워지지 않아서 낮은 wave가 시작되지 않았다"는 순서로 읽어야 합니다.

삭제에 사용하는 전파 정책은 앱의 finalizer가 결정합니다. `resources-finalizer.argocd.argoproj.io/background`가 있으면 background, 그 밖의 전파 정책 finalizer면 foreground입니다. 각 리소스의 DELETE 요청에 이 전파 정책이 실려 나갑니다.

### 2.4 삭제 대상에서 빠지는 리소스

`finalizeApplicationDeletion`은 라이브 오브젝트를 전부 지우지 않습니다. `shouldBeDeleted`와 수집 단계에서 걸러지는 리소스가 있습니다(`controller/appcontroller.go`).

| 리소스 또는 조건 | 삭제 결과 | 비고 |
| --- | --- | --- |
| CustomResourceDefinition(`apiextensions.k8s.io`) | 지우지 않습니다 | CRD는 앱 삭제 cascade에서 제외됩니다 |
| 앱 자기 자신을 가리키는 Application 리소스 | 지우지 않습니다 | UID, 이름, 네임스페이스, 그룹, Kind가 모두 같은 경우입니다 |
| `argocd.argoproj.io/sync-options: Delete=false` | 지우지 않습니다 | 앱 수준 `syncPolicy.syncOptions`로도 지정할 수 있습니다 |
| Helm 주석 `helm.sh/resource-policy: keep` | 지우지 않습니다 | Helm 문서는 이를 `Delete=false`와 같은 동작으로 매핑합니다 |
| AppProject가 허용하지 않는 라이브 리소스 | 수집 단계에서 제외 | 프로젝트 권한 밖의 네임스페이스에 있는 리소스가 해당합니다 |

중요한 점은 여기서 제외된 리소스가 **finalizer 제거를 막지 않는다**는 것입니다. 컨트롤러는 삭제 대상이 아닌 리소스를 남은 목록에서 빼 버리므로, 앱은 정상적으로 사라지고 리소스만 클러스터에 남습니다. 이렇게 남은 리소스가 6장에서 다루는 고아 리소스입니다.

반대로 `Prune=false`는 이 목록에 없습니다. `Prune=false`는 **sync 중의 자동 정리**를 막는 스위치이고, 앱 전체를 삭제할 때의 cascade 삭제는 막지 못합니다. "Prune=false를 걸어 두었으니 앱을 지워도 리소스가 남는다"는 기대는 소스 기준으로 틀립니다. 앱 삭제에서 리소스를 지키려면 `Delete=false`를 써야 합니다.

### 2.5 컨트롤러 로그에서 지금 어디에 있는지 읽기

삭제 중인 앱은 컨트롤러 로그에 다음 문구들을 남깁니다. 이 문구들은 소스의 문자열 그대로입니다.

| 로그 문구 | 의미 | 오류 조건이 남는가 |
| --- | --- | --- |
| `Deleting resources` / `Deleting application's resources with <정책> propagation policy` | cascade 삭제를 시작합니다 | 아니오 |
| `<N> objects remaining for deletion` | 삭제 요청은 나갔는데 아직 리소스가 남아 있어 다음 리컨실리를 기다립니다 | 아니오 |
| `Resource <리소스> requires manual confirmation to delete` | `Delete=confirm` 또는 `Prune=confirm`이 걸린 리소스가 승인을 기다립니다 | 아니오 |
| `Successfully deleted <N> resources` | 이번 wave의 삭제를 마쳤습니다 | 아니오 |
| `Unable to delete application resources: <오류>` | 이벤트와 함께 `DeletionError` 조건을 답니다 | 예 |
| `Resource entries removed from undefined cluster` | 목적지 클러스터를 찾지 못해 finalizer만 떼고 앱을 삭제합니다 | 아니오 |

```bash
# 컨트롤러 워크로드 이름 확인 (설치 방식에 따라 Deployment 또는 StatefulSet)
kubectl -n argocd get deploy,sts | grep application-controller

# 최근 로그에서 문제의 앱만 추리기
kubectl -n argocd logs statefulset/argocd-application-controller --tail=500 \
  | grep 'shop-api' | tail -30
```

로그에 `DeletionError`로 이어지는 오류가 없고 `objects remaining for deletion`만 반복된다면, 원인은 Argo CD가 아니라 **삭제되지 않고 있는 리소스**나 **승인 대기**입니다. 다음 장에서 원인별로 나눠 봅니다.

---

## 3. 원인별 진단과 해결

### 3.1 삭제 확인을 기다리는 경우: `Delete=confirm`과 `Prune=confirm`

가장 먼저 의심할 것은 삭제 확인 대기입니다. Argo CD는 리소스에 `Delete=confirm`을 걸면 앱 삭제 시에도, `Prune=confirm`을 걸면 sync prune 시에도 사람의 확인을 받도록 막습니다. 그런데 컨트롤러 소스(`controller/state.go`의 `isObjRequiresDeletionConfirmation`)를 보면 **앱 삭제 확인 판정이 `Delete=confirm`뿐 아니라 `Prune=confirm`도 함께 봅니다**. 즉 sync prune용으로 걸어 둔 `Prune=confirm` 하나가 앱 전체 삭제를 멈춰 세울 수 있습니다.

```yaml
# 리소스에 삭제 확인을 요구하는 예
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  annotations:
    argocd.argoproj.io/sync-options: Delete=confirm
```

확인은 `argocd app confirm-deletion` 명령이나 UI의 확인 버튼으로 합니다. 이 명령은 Application에 `argocd.argoproj.io/deletion-approved` 주석을 현재 시각(RFC3339)으로 기록합니다(`cmd/argocd/commands/app.go`의 `NewApplicationConfirmDeletionCommand`). 컨트롤러는 `IsDeletionConfirmed(app.DeletionTimestamp.Time)`에서 이 값을 파싱해 **삭제 시각(deletionTimestamp)과 같거나 그보다 뒤인지**를 봅니다(`types.go`). 그래서 주석을 손으로 다는 경우 다음 규칙을 지켜야 합니다.

- 값은 RFC3339 형식이어야 합니다. 예를 들어 `2027-01-02T12:00:00Z` 형태입니다.
- 값이 deletionTimestamp보다 이르면 승인으로 인정되지 않습니다. 노드 시계가 어긋나 있다면 주석 시간을 삭제 시각보다 넉넉히 뒤로 두는 편이 안전합니다.
- 노드가 아니라 컨트롤러가 읽는 Application 오브젝트의 주석이므로, patch 후 컨트롤러가 앱 변경 이벤트를 받으면 삭제가 이어집니다.

```bash
# 확인을 기록하는 표준 방법
argocd app confirm-deletion shop-api

# CLI를 못 쓰는 환경에서 직접 주석 달기
kubectl annotate application shop-api -n argocd --overwrite \
  argocd.argoproj.io/deletion-approved="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

`Prune=confirm`은 sync 중에도 같은 방식으로 동작합니다. 확인이 필요한 리소스를 prune해야 하면 sync 오퍼레이션은 `Syncing` 상태로 남고, UI에 `Confirm Pruning` 버튼이 나타납니다. 확인 전까지 sync는 끝나지 않습니다.

주의할 점이 하나 더 있습니다. 리소스 주석뿐 아니라 **Application 수준 `syncPolicy.syncOptions`에 `Prune=confirm`이나 `Delete=confirm`을 넣어도 모든 리소스에 같은 판정이 적용됩니다**. 앱 전체에 confirm을 걸어 두고 잊어버리면 앱 삭제가 통째로 멈추므로, `syncOptions`에 confirm 계열 옵션이 들어 있는지부터 확인하는 편이 좋습니다.

### 3.2 PreDelete·PostDelete hook이 실패하거나 진행 중인 경우

매니페스트에 `PreDelete` hook이 있으면 컨트롤러는 앱을 리컨실리하면서 Application에 `pre-delete-finalizer.argocd.argoproj.io`와 `/cleanup` finalizer를 자동으로 붙입니다. `PostDelete` hook도 마찬가지입니다. 이 hook들은 **앱 전체 삭제 때만** 실행되고, prune을 포함한 일반 sync에서는 실행되지 않습니다.

- PreDelete hook은 앱 리소스를 지우기 전에 실행됩니다. 컨트롤러는 모든 PreDelete hook이 Healthy가 될 때까지 기다립니다. 완료되면 hook을 정리하고 finalizer를 뗀 뒤, 다음 리컨실리에서 cascade 삭제를 이어 갑니다.
- PostDelete hook은 모든 앱 리소스가 사라진 뒤에 실행됩니다. Argo CD v2.10부터 제공됩니다.
- hook이 실패하면(Job 실패, 파드 크래시 등) 앱은 삭제 중 상태로 남고 `DeletionError` 조건이 붙습니다. 문서에 따르면 Git 저장소의 hook 매니페스트를 고치거나, 실패한 hook 리소스를 직접 지우면 다음 리컨실리에서 삭제가 다시 시도됩니다.
- Helm 차트의 `helm.sh/hook: pre-delete`와 `post-delete`는 각각 `PreDelete`, `PostDelete` hook과 같은 것으로 매핑됩니다.

```bash
# 삭제를 막고 있는 hook Job 확인
kubectl get jobs -n shop -l argocd.argoproj.io/hook

# hook Job의 파드 로그
kubectl logs -n shop job/shop-cleanup-hook --tail=100
```

### 3.3 관리 리소스가 자기 finalizer에 붙잡힌 경우

3.2까지 해당하지 않고 `status.conditions`에도 `DeletionError`가 없는데 삭제가 안 된다면, Argo CD는 오류 없이 **리소스가 사라지기를 기다리는 중**입니다. 기본 전파 정책이 foreground이기 때문에 Argo CD가 보낸 DELETE 요청은 리소스에 deletionTimestamp를 붙이고, 리소스 자신의 finalizer가 정리되어 사라질 때까지 기다립니다. 이 리소스가 Terminating 상태로 남으면 그 wave가 끝나지 않고, 낮은 wave의 리소스들은 시작도 하지 못합니다.

대표적인 원인은 다음과 같습니다.

| 리소스 | 대표 원인 | 확인 | 해결 |
| --- | --- | --- | --- |
| PersistentVolumeClaim | `kubernetes.io/pvc-protection` finalizer가 붙어 있고 아직 사용 중인 파드가 있음 | `kubectl get pvc -n shop -o jsonpath='{range .items[*]}{.metadata.name} {.metadata.deletionTimestamp} {.metadata.finalizers}{"\n"}{end}'` | PVC를 쓰는 파드를 먼저 종료하거나, StatefulSet·Deployment를 정리합니다 |
| PersistentVolume | `kubernetes.io/pv-protection` finalizer가 남아 있음 | `kubectl get pv`와 PVC 바인딩 상태 확인 | PV를 사용하는 파드와 PVC를 정리하면 finalizer가 풀립니다 |
| Namespace | 그 안에 남은 리소스가 있거나 `spec.finalizers`의 `kubernetes` 항목이 남아 있음 | `kubectl get ns shop -o yaml`의 `status.conditions`, `spec.finalizers` | 남은 리소스와 리소스 finalizer를 정리합니다 |
| 사용자 정의 리소스(CR) | operator가 붙인 finalizer를 operator가 풀지 못함 | `kubectl get <kind> <name> -n shop -o jsonpath='{.metadata.deletionTimestamp}{"\n"}{.metadata.finalizers}'` | operator 상태와 로그를 확인하고, 필요한 정리를 마친 뒤 finalizer를 처리합니다 |
| 임의의 리소스 | admission webhook이 죽어 DELETE 요청이 거절됨 | `kubectl describe <kind> <name> -n shop`의 Events, webhook 설정 | webhook을 복구하거나 실패 정책을 점검합니다 |

Namespace가 `Terminating`에 머무는 경우도 같은 구조입니다. Namespace 컨트롤러는 Namespace 안에 남은 리소스를 지우고 `kubernetes` finalizer를 뗍니다. 그래서 Namespace 하나가 멈추면 그 안의 리소스를 참조하는 상위 wave나 같은 wave 리소스가 모두 멈춥니다. Kubernetes 문서는 Namespace가 `Terminating` 단계에 머물 수 있다고 설명하고, 클라우드 벤더의 트러블슈팅 가이드도 남은 리소스, APIService, finalizer 순으로 확인하라고 안내합니다.

```bash
# Argo CD가 앱의 리소스로 알고 있는 목록
argocd app resources shop-api

# destination namespace에서 삭제가 시작된 리소스 찾기
kubectl get deploy,sts,svc,cm,secret,pvc,ing -n shop -o json \
  | jq -r '.items[] | select(.metadata.deletionTimestamp != null)
      | "\(.kind)/\(.metadata.name) finalizers=\(.metadata.finalizers // [])"'

# 남은 리소스가 어느 타입에 있는지 넓게 훑기 (kubectl get all은 일부 타입만 보여 줍니다)
kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n 1 kubectl get -n shop --ignore-not-found -o name
```

### 3.4 목적지 클러스터와 AppProject 문제

컨트롤러가 리소스를 지우려면 목적지 클러스터와 AppProject를 모두 읽을 수 있어야 합니다. 이 단계에서 실패하면 6번 단계에 진입하지 못하고 `DeletionError`가 남습니다.

- **AppProject를 찾지 못하는 경우**: `getAppProj`가 실패해 `DeletionError`가 붙습니다. 앱의 `spec.project`가 가리키는 AppProject가 지워졌거나 이름이 바뀐 경우입니다.
- **목적지 클러스터에 접속하지 못하는 경우**: 라이브 오브젝트 목록을 가져오지 못해 `DeletionError`가 붙습니다. 네트워크, 클러스터 자격 증명, 클러스터 Secret의 CA·토큰을 확인합니다.
- **목적지 클러스터 정의 자체가 없는 경우**: 2.2절에서 본 것처럼 컨트롤러가 finalizer를 떼고 앱을 삭제합니다. 이때 클러스터의 리소스는 하나도 지워지지 않으므로, 나중에 고아 리소스로 남습니다.

```bash
# DeletionError 메시지에 나오는 원인 확인
kubectl get application shop-api -n argocd \
  -o jsonpath='{range .status.conditions[?(@.type=="DeletionError")]}{.message}{"\n"}{end}'

# 앱이 가리키는 프로젝트와 목적지
kubectl get application shop-api -n argocd \
  -o jsonpath='{.spec.project}{"\n"}{.spec.destination}{"\n"}'
```

### 3.5 컨트롤러가 아예 그 앱을 처리하지 않는 경우

`DeletionError`도 없고 컨트롤러 로그에 해당 앱의 삭제 문구도 전혀 없다면, 그 앱이 컨트롤러의 처리 대상에서 빠져 있을 수 있습니다. 소스에서 확인되는 제외 조건은 다음과 같습니다.

| 제외 조건 | 소스 확인 지점 | 확인 방법 |
| --- | --- | --- |
| Application이 컨트롤러가 감시하지 않는 네임스페이스에 있음 | `isAppNamespaceAllowed`, `ARGOCD_APPLICATION_NAMESPACES` | 컨트롤러 실행 인자와 앱의 `metadata.namespace`를 대조합니다 |
| Application 또는 클러스터 Secret에 `argocd.argoproj.io/skip-reconcile: "true"` 주석이 있음 | `canProcessApp`, `clusterSharding` | 두 오브젝트의 annotations를 확인합니다 |
| 클러스터 sharding에서 이 앱의 클러스터를 담당할 컨트롤러가 없음 | `clusterSharding.IsManagedClusterByServer` | 대상 클러스터 Secret의 shard 값과 컨트롤러 `--shard` 인자를 대조합니다 |
| application-controller 파드가 죽었거나 크래시 루프 | 배포 상태 | `kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-application-controller` |

Application의 shard는 목적지 클러스터 Secret의 shard 설정으로 정해집니다. 컨트롤러를 여러 개 띄워 shard를 나눠 쓰는 환경에서 대상 클러스터를 아무 컨트롤러도 맡지 않으면, 그 클러스터를 목적지로 하는 모든 앱의 삭제가 같은 방식으로 멈춥니다. 한 앱만 이상하면 우선 이 표의 항목보다 3.1절부터 3.3절을 봐야 합니다.

### 3.6 증상별 원인과 첫 대응

| 증상 또는 로그 | 가능한 원인 | 첫 대응 |
| --- | --- | --- |
| 조건에 `DeletionError`가 있고 메시지에 리소스 삭제 오류 | 클러스터 접속 실패, 프로젝트 조회 실패, 삭제 호출 거절 | 메시지의 리소스와 원인을 그대로 따라갑니다 |
| 조건에 `DeletionError`가 있고 hook 오류 | PreDelete·PostDelete hook 실패 | hook Job 로그를 보고 매니페스트를 고치거나 hook 리소스를 지웁니다 |
| 조건은 비어 있고 로그에 `requires manual confirmation` | `Delete=confirm` 또는 `Prune=confirm` | `argocd app confirm-deletion`을 실행합니다 |
| 조건은 비어 있고 로그에 `objects remaining for deletion` | 리소스가 자기 finalizer로 삭제 중 | 3.3절의 리소스 목록을 확인합니다 |
| 앱 로그가 전혀 없음 | 네임스페이스, shard, skip-reconcile, 컨트롤러 장애 | 3.5절의 표를 확인합니다 |
| 로그에 `undefined cluster` | 목적지 클러스터 정의가 사라짐 | 앱은 사라지고 리소스가 남으므로 6장으로 이어갑니다 |

---

## 4. cascade와 prune 정책: 다섯 가지 스위치를 구분한다

### 4.1 Application 삭제의 cascade 세 가지

Application을 삭제할 때의 cascade 정책은 finalizer가 결정합니다. UI 삭제 대화상자는 같은 세 가지를 `Foreground`, `Background`, `Non-Cascading`이라는 이름으로 보여 줍니다(Argo CD v3.2부터 목록 화면과 리소스 트리 화면의 동작이 같아졌습니다).

| 정책 | UI 이름 | 붙는 finalizer | 동작 | CLI |
| --- | --- | --- | --- | --- |
| Foreground(기본값) | Foreground | `resources-finalizer.argocd.argoproj.io` 또는 `/foreground` | 관리 리소스를 foreground 전파로 지우고, 모든 리소스가 사라진 뒤에 앱을 지웁니다 | `argocd app delete <app>`(기본값) 또는 `-p foreground` |
| Background | Background | `resources-finalizer.argocd.argoproj.io/background` | 관리 리소스에 background 전파 삭제를 요청하고 앱을 먼저 지웁니다 | `argocd app delete <app> -p background` |
| Non-Cascading(Orphan) | Non-Cascading | 없음 | 전파 정책 finalizer를 떼고 앱 오브젝트만 지웁니다. 리소스는 클러스터에 남습니다 | `argocd app delete <app> --cascade=false` |

`kubectl`로 직접 할 때는 공식 문서의 절차를 따릅니다. non-cascade 삭제는 finalizer를 먼저 떼고 앱을 지우는 두 단계입니다.

```bash
# kubectl로 non-cascade 삭제 (리소스 보존)
kubectl patch app shop-api -n argocd \
  -p '{"metadata": {"finalizers": null}}' --type merge
kubectl delete app shop-api -n argocd

# kubectl로 cascade 삭제 (finalizer를 붙인 뒤 삭제)
kubectl patch app shop-api -n argocd \
  -p '{"metadata": {"finalizers": ["resources-finalizer.argocd.argoproj.io"]}}' --type merge
kubectl delete app shop-api -n argocd
```

`argocd app delete`에는 삭제가 끝날 때까지 기다리는 `--wait` 플래그와, 레이블 셀렉터로 여러 앱을 지우는 `-l` 플래그도 있습니다. `--cascade=false`와 `--propagation-policy`를 함께 주면 API 서버가 `cannot set propagation policy when cascading is disabled` 오류로 거절합니다.

### 4.2 sync 단계의 prune: 별도의 스위치와 기본값

sync 중에 Git에서 사라진 리소스를 정리하는 prune은 앱 삭제와 다른 경로입니다. `gitops-engine/pkg/sync/sync_context.go`와 `controller/sync.go` 기준으로 동작은 다음과 같습니다.

- 자동 sync는 기본적으로 prune을 하지 않습니다. `syncPolicy.automated.prune: true`를 켜야 자동 sync에서도 prune이 일어납니다. 수동 sync에서는 prune을 선택할 수 있습니다.
- prune 삭제의 전파 정책은 기본이 foreground이고, `PrunePropagationPolicy` sync 옵션으로 `background`, `foreground`, `orphan`을 고를 수 있습니다. 이 옵션은 sync prune에만 적용되고 앱 삭제의 전파 정책에는 쓰이지 않습니다.
- `PruneLast=true`는 prune을 마지막 암묵적 wave로 미룹니다. 다른 리소스가 배포되고 Healthy가 되고 모든 wave가 성공한 뒤에 prune이 실행됩니다. Application 수준과 리소스 주석 수준 모두에서 설정할 수 있습니다.
- `Prune=false`는 리소스 주석 또는 앱 `syncOptions`로 걸며, 해당 리소스를 prune하지 않습니다. 리소스 주석이 앱 정책보다 우선합니다. 다만 2.4절에서 본 것처럼 **앱 삭제 cascade는 막지 못합니다**.
- `Prune=confirm`은 prune 전에 확인을 요구하고, sync를 `Syncing` 상태로 붙잡습니다.
- `automated.allowEmpty: true`를 켜지 않으면 자동 sync prune은 대상 리소스가 전부 비는 상황을 막습니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - PrunePropagationPolicy=background
      - PruneLast=true
```

### 4.3 스위치별 동작 비교

이름이 비슷한 옵션들이 sync prune과 앱 삭제에서 각각 어떻게 다른지 한 표로 정리하면 다음과 같습니다.

| 옵션 또는 주석 | 붙는 위치 | sync prune 때 | 앱 삭제 cascade 때 |
| --- | --- | --- | --- |
| `resources-finalizer.argocd.argoproj.io`(+`/foreground`, `/background`) | Application `metadata.finalizers` | 영향 없음 | cascade 삭제를 실행합니다. 정책은 finalizer가 결정합니다 |
| `argocd.argoproj.io/sync-options: Prune=false` | 리소스 주석 또는 앱 `syncOptions` | prune하지 않습니다 | **cascade 삭제는 그대로 합니다** |
| `argocd.argoproj.io/sync-options: Prune=confirm` | 리소스 주석 또는 앱 `syncOptions` | 확인 전까지 sync가 멈춥니다 | 삭제 확인 대상이 되어 승인 전까지 앱 삭제가 멈춥니다 |
| `argocd.argoproj.io/sync-options: Delete=confirm` | 리소스 주석 또는 앱 `syncOptions` | 해당 없음 | 삭제 확인 대상이 되어 승인 전까지 앱 삭제가 멈춥니다 |
| `argocd.argoproj.io/sync-options: Delete=false` | 리소스 주석 또는 앱 `syncOptions` | 해당 없음 | 삭제 대상에서 빠집니다. 리소스가 남습니다 |
| `helm.sh/resource-policy: keep` | 리소스 주석 | 해당 없음 | `Delete=false`와 같은 효과로 삭제 대상에서 빠집니다 |
| `PrunePropagationPolicy` | 앱 `syncOptions` | prune 삭제의 전파 정책을 정합니다(기본 foreground) | 적용되지 않습니다 |
| `PruneLast=true` | 앱 `syncOptions` 또는 리소스 주석 | prune을 마지막 wave로 미룹니다 | 적용되지 않습니다. 앱 삭제는 원래 wave 역순입니다 |

실무에서 가장 자주 나오는 오해가 세 가지 있습니다. 첫째, `Prune=false`를 걸어 두면 앱을 지워도 리소스가 남는다고 생각하는 경우입니다. 앱 삭제에서 리소스를 지키려면 `Delete=false`를 써야 합니다. 둘째, `--cascade=orphan`을 주면 Argo CD가 리소스를 놓아 줄 것이라 기대하는 경우입니다. 셋째, `resources-finalizer`를 떼면 이후 삭제가 안전할 것이라 기대하는 경우입니다. finalizer가 없는 앱을 `kubectl delete`로 지우면 앱만 즉시 사라지고 관리 리소스는 추적 정보까지 남은 채 클러스터에 남습니다.

### 4.4 `kubectl delete application --cascade=orphan`이 통하지 않는 이유

Kubernetes의 `--cascade` 옵션은 ownerReferences를 따라가는 가비지 컬렉션에 대해 전파 정책(foreground, background, orphan)을 정하는 옵션입니다. `--cascade=orphan`은 삭제되는 오브젝트의 **dependents**를 고아로 만들라는 뜻이고, 오브젝트에 붙은 커스텀 finalizer를 떼어 주는 옵션이 아닙니다.

Argo CD의 `resources-finalizer.argocd.argoproj.io`는 Argo CD 컨트롤러가 처리하는 커스텀 finalizer입니다. 그래서 `kubectl delete application shop-api -n argocd --cascade=orphan`을 실행해도 Argo CD finalizer는 그대로 남고, 컨트롤러는 계속 관리 리소스를 지우려고 합니다. Argo CD 문서가 non-cascade 삭제를 "finalizer를 먼저 떼고 삭제"로 안내하는 이유가 여기 있습니다. ApplicationSet 문서도 `kubectl delete applicationset --cascade=orphan`이 Application의 `resources-finalizer`를 남기므로 클러스터 리소스 보존이 되지 않는다고 경고합니다.

> Kubernetes의 `--cascade` 옵션은 ownerReferences를 따라가는 가비지 컬렉션에만 적용됩니다. Argo CD의 `resources-finalizer`는 커스텀 finalizer이므로 `--cascade=orphan`으로는 떼이지 않습니다.

### 4.5 안전한 사용 패턴

- App of Apps 구조에서는 부모 앱이 자식 Application 매니페스트를 Git으로 관리합니다. 자식에 cascade를 원하면 매니페스트의 `metadata.finalizers`에 finalizer를 선언합니다. 자식 앱을 Argo CD 관리에서 빼면서 리소스를 남기려면 non-cascading 삭제를 쓰되, 부모 앱이 다시 자식을 만들지 않도록 Git 매니페스트를 먼저 정리해야 합니다.
- ApplicationSet이 만든 Application은 템플릿에 `preserveResourcesOnDeletion` 설정이 없으면 ApplicationSet 컨트롤러가 finalizer를 자동으로 붙입니다. 이 동작과 함정은 [Argo CD ApplicationSet 글](https://find-marshmello.tistory.com/325)의 4.3절에서 자세히 다뤘습니다.
- 삭제 전에는 `argocd app resources <app>`로 어떤 리소스가 같이 지워질지 확인하고, `argocd app delete <app> --wait`로 삭제 완료 이벤트까지 지켜보는 편이 좋습니다. `--wait`는 Watch 이벤트로 삭제 완료를 기다립니다.
- 정책 finalizer는 매니페스트에 하나만 선언합니다. 여러 개가 섞이면 finalizers 배열에서 먼저 나오는 것이 정책을 결정합니다.

---

## 5. 안전하게 빠져나오기: 삭제를 끝내거나 앱만 떼기

### 5.1 응급 절차 결정 트리

삭제가 멈춘 앱을 만났을 때는 "삭제를 끝까지 진행할 것인가"와 "앱만 떼어내고 리소스는 남길 것인가"를 먼저 정합니다. 이 결정은 되돌릴 수 없으므로 첫 판단이 중요합니다. 다음 순서로 확인합니다.

```text
삭제가 멈춘 Application
  |
  +-- status.conditions에 DeletionError가 있는가?
  |     |
  |     +-- 예: 메시지의 원인을 고친다
  |     |     (프로젝트 복구, 클러스터 접속 복구, hook 수정/삭제)
  |     |
  |     +-- 아니오: 컨트롤러 로그를 본다
  |           |
  |           +-- requires manual confirmation --> argocd app confirm-deletion
  |           |
  |           +-- objects remaining --> 남은 리소스와 finalizer 확인
  |           |
  |           +-- 로그가 없음 --> namespace/shard/skip-reconcile/컨트롤러 확인
  |
  +-- 리소스까지 지우고 싶은가?
  |     |
  |     +-- 예: 막는 리소스/hook을 정리한 뒤 컨트롤러가 다시 진행하도록 둔다
  |     |
  |     +-- 아니오: 리소스는 남기고 앱 오브젝트만 제거한다 (5.3절)
```

삭제를 계속 진행하는 쪽이라면 대부분은 3장의 원인 하나를 풀어 주는 것으로 끝납니다. 컨트롤러는 앱이나 관리 리소스에 변경이 생기면 다시 리컨실리하므로, 원인을 고친 뒤 별도의 강제 조작 없이 삭제가 이어지는 경우가 많습니다.

### 5.2 삭제를 계속 진행하는 경우

| 막고 있는 것 | 조치 | 확인 |
| --- | --- | --- |
| 삭제 확인 대기 | `argocd app confirm-deletion shop-api` | `deletion-approved` 주석이 deletionTimestamp 이상인지 봅니다 |
| 실패한 PreDelete·PostDelete hook | Git 매니페스트를 고치거나 실패한 hook 리소스를 삭제합니다 | hook Job과 파드 로그가 성공인지 봅니다 |
| 끝나지 않는 리소스 하나 | 그 리소스의 finalizer를 처리할 컨트롤러를 복구하거나, 필요한 정리를 마친 뒤 finalizer를 제거합니다 | `deletionTimestamp`와 finalizers가 비었는지 봅니다 |
| AppProject 누락 | 앱이 가리키는 프로젝트를 복구하거나 앱의 `spec.project`를 고칩니다 | `DeletionError` 메시지가 사라지는지 봅니다 |
| 목적지 클러스터 접속 불가 | 클러스터 Secret의 주소, CA, 토큰과 네트워크를 점검합니다 | 컨트롤러에서 라이브 오브젝트 조회가 되는지 봅니다 |
| 컨트롤러 제외 조건 | 네임스페이스 허용 목록, shard, skip-reconcile 주석을 해제합니다 | 컨트롤러 로그에 앱 처리가 다시 보이는지 봅니다 |

리소스 하나를 Argo CD CLI로 직접 지워야 할 때는 `argocd app delete-resource`를 씁니다. 이 명령은 리소스 하나를 골라 삭제하고, 옵션에 따라 전파 정책을 바꿉니다(`server/application/application.go`의 `Server.DeleteResource`).

- 옵션 없음: foreground 전파로 삭제합니다.
- `--orphan`: orphan 전파로 삭제합니다. dependents는 남습니다.
- `--force`: background 전파에 유예 기간 0초로 삭제합니다.

```bash
# 예: 삭제를 막는 커스텀 리소스 하나를 orphan 전파로 제거
argocd app delete-resource shop-api \
  --group example.com --kind ShopDatabase --resource-name shop-db \
  --namespace shop --orphan

# 예: 네임스페이스 리소스 하나를 강제로 제거
argocd app delete-resource shop-api \
  --kind Namespace --resource-name shop --force
```

리소스의 finalizer를 직접 제거하는 patch는 그 finalizer의 정리가 끝났다고 확신할 때만 씁니다. Kubernetes 문서도 삭제가 멈춘 오브젝트의 finalizer를 무작정 떼지 말라고 경고합니다. finalizer가 막고 있던 정리 작업을 다른 방법으로 끝내지 않고 떼면, 리소스는 사라지지만 외부 시스템이나 종속 오브젝트가 어중간한 상태로 남을 수 있습니다.

### 5.3 리소스는 남기고 앱만 떼는 경우

삭제를 접고 Argo CD 관리만 해제하려면 전파 정책 finalizer를 뗍니다. 방법은 두 가지이고, 지우는 범위가 다릅니다.

첫째는 `argocd app delete shop-api --cascade=false`입니다. API 서버가 앱의 전파 정책 finalizer 세 가지만 제거하는 패치를 보내고 나서 DELETE를 호출합니다. PreDelete·PostDelete hook finalizer는 이 패치에 포함되지 않으므로, hook이 걸린 앱이라면 hook finalizer가 남아 오브젝트가 바로 사라지지 않을 수 있습니다.

둘째는 kubectl로 finalizer를 직접 patch하는 방법입니다. 공식 문서의 non-cascade 삭제 절차 그대로입니다.

```bash
# 현재 finalizer를 먼저 확인합니다
kubectl get application shop-api -n argocd -o jsonpath='{.metadata.finalizers}{"\n"}'

# 모든 finalizer 제거 (공식 문서의 non-cascade 삭제)
kubectl patch application shop-api -n argocd --type=merge \
  -p '{"metadata":{"finalizers":null}}'

# Argo CD 전파 finalizer만 떼고 다른 컨트롤러의 finalizer는 남기는 예
# (남길 항목을 배열에 직접 적으므로 먼저 목록을 확인해야 합니다)
kubectl patch application shop-api -n argocd --type=merge \
  -p '{"metadata":{"finalizers":["audit.example.com/hold"]}}'
```

주의할 점은 다음과 같습니다.

> finalizer를 떼는 순간 오브젝트는 사라집니다. cascade 삭제도 hook 실행도 더 이상 진행되지 않으므로, 리소스를 클러스터에 남기기로 결정한 경우에만 사용합니다.

- finalizers 배열이 비는 순간 API 서버가 오브젝트를 삭제합니다. patch는 컨트롤러의 다음 동작을 기다리지 않고 즉시 오브젝트를 없앱니다. 그래서 cascade 삭제도, hook 실행도 더 이상 진행되지 않습니다.
- 이미 `deletionTimestamp`가 붙은 앱에 `--cascade=false`를 보내면 finalizer 패치 직후 오브젝트가 사라지고, 이어지는 DELETE 호출이 `NotFound`를 받을 수 있습니다. 명령 결과 문구만 믿지 말고 `kubectl get application shop-api -n argocd`로 실제 오브젝트가 사라졌는지 확인해야 합니다.
- `metadata.finalizers: null` patch는 Argo CD 이름이 아닌 finalizer까지 모두 지웁니다. 다른 컨트롤러가 관리하는 finalizer가 있었다면 그 정리 작업도 함께 건너뜁니다.
- 앱 오브젝트를 이렇게 제거해도 클러스터의 리소스에는 Argo CD의 추적 메타데이터(`argocd.argoproj.io/tracking-id` 주석 또는 `app.kubernetes.io/instance` 레이블)가 남습니다. 나중에 같은 이름의 Application을 다시 만들면 남은 리소스가 그 앱의 관리 대상으로 다시 인식될 수 있습니다.

```bash
# 앱이 사라진 뒤에도 리소스가 남아 있는지 확인
kubectl get deploy,sts,svc,cm,secret,pvc -n shop

# 추적 주석으로 이 앱이 관리하던 리소스 찾기 (기본 추적 방식이 annotation인 경우)
kubectl get deployment -n shop -o json \
  | jq -r '.items[] | select(.metadata.annotations["argocd.argoproj.io/tracking-id"] // "" | startswith("shop-api:")) | .metadata.name'
```

### 5.4 응급 조작 전에 해 두면 좋은 것

- **백업**: 앱 매니페스트와 남길 리소스의 YAML을 먼저 저장합니다. `kubectl get application shop-api -n argocd -o yaml > backup-app.yaml`과 같은 형태면 충분합니다.
- **영향 범위 확인**: `argocd app resources shop-api`로 어떤 리소스가 앱에 속하는지 확인합니다. 데이터베이스, PVC, 외부 로드밸런서처럼 지우면 되돌리기 어려운 리소스가 섞여 있으면 cascade를 계속할지 다시 판단합니다.
- **다른 앱과 공유하는 리소스**: `SharedResourceWarning` 조건이 붙은 앱은 같은 리소스를 다른 앱과 함께 관리합니다. 한 앱을 지울 때 그 리소스가 사라질 수 있습니다(앱 3.6.7의 삭제 경로는 `shouldBeDeleted`만 보고 다른 앱과의 공유 여부를 따로 보지 않습니다).
- **삭제 후 확인**: 앱 오브젝트가 사라졌는지, 남기기로 한 리소스가 존재하는지, 다시 관리해야 할 리소스가 있는지 순서로 확인합니다.

---

## 6. 고아 리소스(Orphaned Resources) 안전 정리

### 6.1 Argo CD가 고아 리소스로 보는 것

Argo CD 문서는 고아 리소스를 **어느 Application에도 속하지 않는 최상위 네임스페이스 리소스**로 정의합니다. 앱 삭제가 멈춘 상황에서는 2.4절의 `shouldBeDeleted` 제외 리소스와, non-cascading 삭제로 남긴 리소스가 대표적인 고아 리소스가 됩니다. 그 밖에 Git에서 리소스를 지웠는데 prune하지 않아 남은 리소스, 예전 앱이 만들고 관리가 끊긴 리소스도 같은 자리에 놓입니다.

모니터링은 AppProject 단위로 켜고, 컨트롤러는 앱의 목적지 네임스페이스에서 최상위 리소스를 나열한 뒤 각 앱이 관리하는 리소스 목록을 빼는 방식으로 고아 리소스를 찾습니다. 감지 범위에는 다음 제약이 있습니다.

| 항목 | 내용 |
| --- | --- |
| 대상 범위 | 앱의 `spec.destination.namespace` 안의 최상위 네임스페이스 리소스 |
| 감지하지 않는 것 | 클러스터 스코프 리소스, 다른 리소스에 종속된 하위 리소스 |
| 기본 제외 | `default` 네임스페이스의 `kubernetes` Service, 이름이 `default`인 ServiceAccount, 모든 네임스페이스의 `kube-root-ca.crt` ConfigMap |
| 프로젝트 설정 제외 | AppProject가 허용하지 않는 네임스페이스 리소스, `orphanedResources.ignore` 규칙에 맞는 리소스 |
| 경고 조건 | `OrphanedResourceWarning` 조건은 `orphanedResources.warn`을 `true`로 둔 경우에만 생깁니다 |

`orphanedResources`를 켜기만 하고 `warn`을 비워 두면 소스의 `IsWarn()`이 거짓을 반환해 경고 조건이 생기지 않습니다. 경고까지 받으려면 `warn: true`를 명시해야 합니다. 다만 공식 문서는 경고를 먼저 끄고 시작하는 편을 권합니다. 리소스가 많은 네임스페이스, 특히 `kube-system` 같은 곳에 모니터링을 켜면 Argo CD 인스턴스에 성능 부담이 생길 수 있으므로 범위가 잘 잡힌 프로젝트에만 켜는 편이 안전합니다.

### 6.2 AppProject에서 모니터링 켜기

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: shop
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/example/shop-manifests.git
  destinations:
    - namespace: shop
      server: https://kubernetes.default.svc
  orphanedResources:
    # 처음에는 false로 두고 UI에서만 확인한 뒤 true로 바꿉니다
    warn: true
    ignore:
      - kind: Secret
        name: "shop-tls-*"
      - group: cert-manager.io
        kind: Certificate
        name: "*"
```

`ignore` 항목은 `group`, `kind`, `name`을 받고, 값은 glob 패턴을 지원합니다. `kind`나 `name`을 비워 두면 그 필드는 모든 값과 일치합니다. cert-manager가 만든 Secret이나 다른 operator가 자동으로 만드는 리소스처럼 "Argo CD가 관리하지 않는 것이 정상"인 리소스를 ignore에 넣어 두면 경고가 줄어듭니다.

### 6.3 고아 리소스 목록 확인

- UI: Application 상세 화면에서 `Show Orphaned` 필터를 켜면 고아 리소스가 트리에 표시됩니다.
- CLI: `argocd app resources shop-api --orphaned`는 고아 리소스만 출력합니다. 이 목록은 AppProject의 고아 리소스 모니터링이 켜져 있을 때 계산되므로, 아무것도 나오지 않는다면 프로젝트 설정부터 확인합니다.
- kubectl: 추적 주석과 ownerReferences를 직접 확인해 "이 리소스가 정말 어디에도 속하지 않는지"를 검증합니다.

```bash
# CLI로 고아 리소스만 보기
argocd app resources shop-api --orphaned

# 리소스의 추적 정보와 ownerReferences 확인
kubectl get deployment legacy-api -n shop \
  -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/tracking-id}{"\n"}{.metadata.labels.app\.kubernetes\.io/instance}{"\n"}{.metadata.ownerReferences}{"\n"}'
```

Argo CD v3.x의 기본 리소스 추적 방식은 `annotation`이고, 이때 추적 정보는 `argocd.argoproj.io/tracking-id` 주석에 `<앱 이름>:<group>/<kind>:<namespace>/<name>` 형식으로 기록됩니다. 예를 들어 `shop-api:apps/Deployment:shop/shop-web` 같은 값입니다. 추적 방식을 `label`로 바꾼 클러스터라면 `app.kubernetes.io/instance` 레이블을 봅니다.

### 6.4 안전하게 정리하는 절차

고아 리소스는 Argo CD가 더 이상 관리하지 않는 리소스이지만, 지워도 되는 리소스라는 뜻은 아닙니다. 다음 순서로 정리합니다.

| 순서 | 할 일 | 명령 예시 |
| --- | --- | --- |
| 1 | 백업 | `kubectl get deployment legacy-api -n shop -o yaml > backup-legacy-api.yaml` |
| 2 | 소유 관계 확인 | ownerReferences가 비어 있는지, 추적 주석이 어느 앱의 것인지 확인합니다 |
| 3 | 다른 관리 주체 확인 | 다른 Argo CD 앱, Helm 릴리스, operator가 관리하는 리소스가 아닌지 레이블과 주석을 봅니다 |
| 4 | 영향 확인 | PVC처럼 데이터가 걸린 리소스, 외부 노출이 걸린 Service와 Ingress는 먼저 트래픽과 데이터를 확인합니다 |
| 5 | 삭제 | `kubectl delete deployment legacy-api -n shop` |
| 6 | 재확인 | 목록을 다시 조회해 줄어든 것을 확인하고, 필요하면 ignore 규칙을 추가합니다 |

- 삭제 전에 `kubectl describe`로 Events와 finalizer를 확인하면 삭제가 멈출 리소스를 미리 걸러낼 수 있습니다.
- 여러 리소스를 한 번에 지우기보다 하나씩 지우고 목록을 다시 보는 편이 안전합니다. 고아 리소스 목록에 남아 있던 리소스가 어떤 앱의 Sync 결과였을 가능성도 있기 때문입니다.
- 같은 리소스가 `SharedResourceWarning`의 대상이었다면 앱 삭제 뒤 다른 앱이 그것을 다시 만들거나, 반대로 다른 앱이 그것을 잃을 수 있습니다. 정리 전후로 관련 앱의 sync 상태를 함께 봅니다.

> 고아 리소스 목록은 "Argo CD가 관리하지 않는 리소스" 목록이지 "지워도 되는 리소스" 목록이 아닙니다. 삭제 전에 백업과 소유 관계 확인을 먼저 하고, operator가 만드는 리소스는 ignore 규칙으로 분리합니다.

### 6.5 고아 리소스 정리에서 자주 하는 실수

| 실수 | 결과 | 예방 |
| --- | --- | --- |
| `Prune=false`를 걸어 두면 앱 삭제 때도 보존된다고 믿음 | 앱을 지우는 순간 리소스가 삭제됩니다 | 앱 삭제에서 보존하려면 `Delete=false`를 씁니다 |
| 삭제 표시만 확인하고 finalizer를 무시 | 리소스는 사라지지 않고 같은 목록이 반복됩니다 | `kubectl get <kind> <name> -o jsonpath='{.metadata.finalizers}'`를 먼저 봅니다 |
| operator가 만든 리소스를 고아 리소스로 오인해 삭제 | operator가 다시 만드는 무한 반복이나 장애 | AppProject `ignore` 규칙과 주석·레이블 확인 |
| 같은 이름의 앱을 다시 만들기 | 추적 주석이 남은 리소스를 새 앱이 다시 관리 대상으로 인식할 수 있습니다 | 새 앱을 만들기 전에 남은 리소스의 추적 주석을 정리하거나 의도한 채택인지 확인합니다 |
| `kube-system`에 모니터링을 켬 | 컨트롤러 부하가 커집니다 | 문서 안내대로 범위가 좁은 프로젝트에만 켭니다 |

---

## 7. 점검표와 정리

### 7.1 5분 점검표

| 점검 | 명령 또는 확인 지점 | 통과 기준 |
| --- | --- | --- |
| 삭제 요청이 접수됐는가 | `kubectl get application <app> -n argocd -o jsonpath='{.metadata.deletionTimestamp}'` | 값이 비어 있지 않음 |
| 누가 붙잡고 있는가 | 같은 명령으로 `.metadata.finalizers` 확인 | Argo CD 전파 finalizer, hook finalizer, 외부 finalizer 구분 |
| 컨트롤러가 오류를 냈는가 | `.status.conditions[]`의 `DeletionError` | 메시지의 원인을 해결 |
| 컨트롤러가 어디까지 갔는가 | application-controller 로그의 `objects remaining`, `requires manual confirmation` | 해당 문구에 맞는 조치 |
| 무엇이 남았는가 | `argocd app resources <app>`, `kubectl get ... deletionTimestamp` | 남은 리소스의 finalizer 확인 |
| 삭제 확인이 필요한가 | `Delete=confirm`, `Prune=confirm`, 앱 `syncOptions` | 필요하면 `argocd app confirm-deletion` |
| 컨트롤러가 이 앱을 보는가 | 네임스페이스 허용 목록, shard, `skip-reconcile` 주석, controller 파드 | 처리 대상에서 빠져 있지 않음 |
| 리소스를 남길 것인가 | `--cascade=false` 또는 finalizer patch | 앱 오브젝트만 사라지고 리소스 보존 |
| 삭제 후 남은 것은 | `argocd app resources <app> --orphaned` | 의도한 리소스만 남았는지 확인 |

### 7.2 정리

Application 삭제가 멈추는 이유는 하나의 버그가 아니라, finalizer를 비우는 책임이 여러 단계로 나뉘어 있기 때문입니다. API 서버는 deletionTimestamp를 기록하고, 컨트롤러는 프로젝트와 클러스터를 확인한 뒤 hook, cascade 삭제, 확인 대기, wave 순서를 차례로 처리하고, 그 마지막에야 Argo CD finalizer를 뗍니다. 따라서 삭제가 멈췄을 때는 **finalizers 목록, DeletionError 조건, 컨트롤러 로그의 대기 문구** 세 가지를 보면 어느 단계에 서 있는지 알 수 있습니다.

정책 스위치는 세 계층으로 나눠 기억하는 편이 좋습니다. 앱 삭제의 cascade는 `resources-finalizer` 계열 finalizer가 결정하고, sync prune은 `PrunePropagationPolicy`, `PruneLast`, `Prune=false`, `Prune=confirm`이 결정하며, 앱 삭제에서 리소스를 보존하는 스위치는 `Delete=false`(Helm의 `resource-policy: keep` 포함)입니다. `Prune=false`는 앱 삭제를 막지 못하고, `kubectl delete --cascade=orphan`은 Argo CD finalizer를 떼지 못합니다.

> 삭제가 멈추면 먼저 `metadata.finalizers`와 `DeletionError`를 읽고, 그다음에 컨트롤러 로그에서 `requires manual confirmation`과 `objects remaining for deletion`을 찾습니다. 원인을 고치면 컨트롤러가 이어서 처리합니다. 정말 앱만 떼어야 할 때만 finalizer를 제거하고, 남은 리소스는 추적 주석과 고아 리소스 모니터링으로 확인한 뒤 안전하게 정리합니다.

---

## 참고 문서

- [Argo CD 공식 문서, App Deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/)
- [Argo CD 공식 문서, Orphaned Resources Monitoring](https://argo-cd.readthedocs.io/en/stable/user-guide/orphaned-resources/)
- [Argo CD 공식 문서, Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Argo CD 공식 문서, Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Argo CD 공식 문서, Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD 공식 문서, Resource Tracking](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/)
- [Argo CD 공식 문서, Annotations and Labels](https://argo-cd.readthedocs.io/en/stable/user-guide/annotations-and-labels/)
- [Argo CD 공식 문서, App of Apps와 Cascading Deletion](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [Argo CD 공식 문서, Application Pruning & Resource Deletion](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Application-Deletion/)
- [Argo CD 공식 문서, Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
- [argocd app delete 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_delete/)
- [argocd app confirm-deletion 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_confirm-deletion/)
- [argocd app delete-resource 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_delete-resource/)
- [argocd app resources 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_resources/)
- [Argo CD v3.6.7 릴리스](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7)
- [Argo CD v3.6.7 소스, controller/appcontroller.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/appcontroller.go)
- [Argo CD v3.6.7 소스, controller/state.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/state.go)
- [Argo CD v3.6.7 소스, controller/sort_delete.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/sort_delete.go)
- [Argo CD v3.6.7 소스, controller/hook.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/hook.go)
- [Argo CD v3.6.7 소스, server/application/application.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/server/application/application.go)
- [Argo CD v3.6.7 소스, application_defaults.go(finalizer 상수)](https://github.com/argoproj/argo-cd/blob/v3.6.7/pkg/apis/application/v1alpha1/application_defaults.go)
- [Argo CD v3.6.7 소스, types.go(Application 조건과 finalizer 헬퍼)](https://github.com/argoproj/argo-cd/blob/v3.6.7/pkg/apis/application/v1alpha1/types.go)
- [Argo CD v3.6.7 소스, gitops-engine sync_context.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/gitops-engine/pkg/sync/sync_context.go)
- [Argo CD v3.6.7 소스, cmd/argocd/commands/app.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/cmd/argocd/commands/app.go)
- [Argo CD v3.6.7 소스, common/common.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/common/common.go)
- [Kubernetes 문서, Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)
- [Kubernetes 문서, Garbage Collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)
- [Kubernetes 문서, Use Cascading Deletion](https://kubernetes.io/docs/tasks/administer-cluster/use-cascading-deletion/)
- [Kubernetes 문서, Share a Cluster with Namespaces](https://kubernetes.io/docs/tasks/administer-cluster/namespaces/)
- [Kubernetes 블로그, Using Finalizers to Control Deletion](https://kubernetes.io/blog/2021/05/14/using-finalizers-to-control-deletion/)
- [Google Cloud 문서, Troubleshoot namespace stuck in the Terminating state](https://cloud.google.com/kubernetes-engine/docs/troubleshooting/terminating-namespaces)
- [티스토리, DevOps 심화 Argo CD와 GitOps 드리프트 감지](https://find-marshmello.tistory.com/307)
- [티스토리, GitOps Argo CD ComparisonError·SyncError 트러블슈팅](https://find-marshmello.tistory.com/316)
- [티스토리, GitOps Argo CD ApplicationSet](https://find-marshmello.tistory.com/325)
