# [DevOps 심화] Argo CD와 GitOps 드리프트 감지 — 운영 클러스터와 Git 상태를 맞추는 전략

운영 클러스터에서 장애를 급하게 수습하느라 `kubectl scale`이나 `kubectl edit`로 값을 바꾸고 나면, Git에는 그 변경이 남지 않습니다. 잠시 뒤 Argo CD 대시보드에는 `OutOfSync`가 뜨고, `selfHeal`을 켜 둔 애플리케이션이라면 몇 초 뒤 누군가가 방금 손으로 고친 값이 조용히 되돌아갑니다. 반대로 자동 동기화를 끄고 `ignoreDifferences`만 쌓아 두면, 진짜 드리프트와 비교 과정에서 생긴 노이즈를 구분하지 못한 채 `OutOfSync` 경고가 영원히 남습니다.

GitOps에서 말하는 드리프트(drift)는 "Git과 클러스터가 다르다"는 한 문장으로 끝나지 않습니다. 무엇을 원하는 상태(desired state)로 볼 것인지, 그 상태를 어떤 알고리즘으로 라이브 상태(live state)와 비교하는지, 얼마의 주기로 비교하는지, 그리고 차이를 발견했을 때 자동으로 교정할지 사람의 승인을 기다릴지가 모두 겹쳐 만들어진 결과입니다. 이 구분 없이 자동 교정부터 켜면 오탐을 계속 "고치는" 루프에 빠지고, prune을 켜면 살아 있어야 할 리소스까지 사라집니다.

본 아티클에서는 OpenGitOps의 GitOps 원칙을 기준점으로 삼아 Argo CD가 원하는 상태와 라이브 상태를 어떻게 비교하는지, 3가지 diff 전략과 비교 주기, `OutOfSync`가 계속 남는 오탐의 원인과 `ignoreDifferences` 설정, `selfHeal`과 `prune`을 안전하게 쓰는 법, `Sync Window`와 diff 게이트·알림·고아 리소스 모니터링까지 운영 전략을 분석합니다.

이 글의 근거는 2026-12-31에 확인한 Argo CD 공식 문서(문서 `stable`, 2026-12-15 공개된 최신 릴리스 v3.6.7 기준 v3.6 계열), OpenGitOps의 GitOps Principles v1.0.0, Kubernetes 공식 문서입니다. 필자가 별도의 클러스터를 띄워 부하나 시간을 측정한 실험 결과는 없으며, 본문의 매니페스트와 명령은 공식 문서에 정의된 필드와 플래그를 기준으로 한 설명용 예시입니다. 수치(기본 주기, 기본 타임아웃 등)는 모두 문서에 적힌 기본값입니다.

---

## 1. GitOps와 드리프트 — 무엇이 "다르다"는 것인가

### 1.1 OpenGitOps 4원칙 — Git을 진실의 원천으로 만드는 최소 조건

GitOps는 특정 도구의 이름이 아니라 운영 방식의 정의입니다. CNCF GitOps Working Group이 운영하는 OpenGitOps는 GitOps Principles v1.0.0에서 네 가지 원칙을 명시합니다.

| 원칙 | 공식 정의(요약) | 운영에서 이 원칙이 깨지는 전형적인 모습 |
|---|---|---|
| Declarative | GitOps로 관리되는 시스템은 원하는 상태를 선언적으로 표현해야 함 | Deploy 이후 `kubectl patch`·콘솔 클릭으로 값을 바꾸는 절차가 표준처럼 남아 있음 |
| Versioned and Immutable | 원하는 상태는 불변성, 버전 관리, 전체 이력 보존이 강제되는 곳에 저장 | 누가 언제 값을 바꿨는지 Git 이력으로 복원할 수 없음 |
| Pulled Automatically | 소프트웨어 에이전트가 원하는 상태 선언을 소스에서 자동으로 당겨옴 | CI 파이프라인이 클러스터 API에 직접 `kubectl apply`를 밀어 넣는 push 배포 |
| Continuously Reconciled | 에이전트가 실제 상태를 지속적으로 관찰하고 원하는 상태를 적용하려 시도 | 배포는 한 번으로 끝나고, 이후 클러스터가 Git과 어긋난 것은 아무도 보지 않음 |

네 번째 원칙인 "Continuously Reconciled"가 드리프트 감지가 존재하는 자리입니다. 앞의 세 원칙만 지키면 Git은 배포 입력값일 뿐이고, 클러스터는 시간이 지나면서 Git과 다른 상태로 흘러갑니다. Argo CD의 Application controller는 바로 이 네 번째 원칙을 구현하는 컴포넌트로, 공식 문서는 "실행 중인 애플리케이션을 지속적으로 모니터링하고 현재의 라이브 상태를 저장소에 명시된 원하는 상태와 비교하며, `OutOfSync` 상태를 감지하고 선택적으로 교정 조치를 취한다"고 설명합니다.

### 1.2 드리프트는 한 종류가 아니다 — 네 가지 얼굴

실무에서 "드리프트가 났다"고 말할 때 실제로는 서로 다른 네 가지 상황이 섞여 있습니다. Argo CD 화면에는 모두 `OutOfSync` 근처로 보이지만, 원인과 대응은 정반대인 경우가 많습니다.

| 유형 | 전형적인 예 | Argo CD에서의 관찰 | 잘못 대응했을 때의 결과 |
|---|---|---|---|
| Git이 앞선 변경 | 매니페스트 커밋 후 아직 sync 전 | `OutOfSync` → sync 시 `Synced` | 정상 배포. auto-sync면 자동 반영 |
| 클러스터가 앞선 변경 | 긴급 `kubectl edit`, HPA가 아닌데 누가 `replicas` 수정, 다른 오퍼레이터가 필드 변경 | `OutOfSync`가 계속 유지 | `selfHeal`이면 수동 조치가 몇 초 만에 되돌아감. 꺼 두면 영원히 `OutOfSync` |
| Git에 없는 리소스 | 누군가 직접 만든 Deployment, 도구가 만든 ConfigMap | extraneous 리소스로 표시, prune 대상 | `prune: true`면 삭제됨. `IgnoreExtraneous`·`Prune=false`로 제외 가능 |
| 비교 노이즈(오탐) | 웹훅이 주입한 사이드카, Helm `randAlphaNum`, HPA의 `spec.metrics` 재정렬, 단위 정규화 | sync 직후에도 `OutOfSync` | `selfHeal` 루프, 경고 피로, prune 오작동 |

이 표에서 세 번째와 네 번째가 운영을 가장 많이 망칩니다. 두 경우 모두 "Git이 진실"이라는 전제 자체는 맞지만, Argo CD가 비교하는 대상과 실제로 사람이 의도한 상태가 다르기 때문에 차이가 납니다. 그래서 운영 전략은 `selfHeal`을 켜는 것으로 끝나지 않고, 비교 자체를 정확하게 만드는 작업(3장)과 교정의 범위를 제한하는 작업(4장)이 함께 가야 합니다.

### 1.3 Argo CD의 두 축: Sync Status와 Health Status

Argo CD는 애플리케이션 상태를 두 개의 독립적인 축으로 보여줍니다.

- **Sync Status** — Git에 선언된 원하는 상태와 클러스터의 라이브 상태가 일치하는가. `Synced`, `OutOfSync`, `Unknown` 값이 쓰입니다.
- **Health Status** — 리소스가 실제로 정상 가동 중인가. Argo CD는 애플리케이션의 헬스를 "애플리케이션이 소유한 즉시 자식 리소스들의 헬스 중 가장 나쁜 값"으로 계산하며, 우선순위는 `Healthy` > `Suspended` > `Progressing` > `Missing` > `Degraded` > `Unknown` 순입니다(공식 Resource Health 문서). 예를 들어 `Missing` 리소스와 `Degraded` 리소스가 함께 있으면 앱은 `Degraded`로 표시됩니다.

두 축을 조합하면 운영 판단이 달라집니다.

| 조합 | 해석 | 운영에서의 의미 |
|---|---|---|
| Synced + Healthy | Git과 일치하고 정상 가동 | 정상 상태 |
| Synced + Progressing / Degraded | Git과는 같지만 기동 중이거나 실패 | sync는 성공했어도 배포 실패일 수 있음. health를 봐야 함 |
| OutOfSync + Healthy | Git과 다르지만 서비스는 정상 | 수동 변경이 반영된 상태일 수 있음. 즉시 교정하면 장애 대응이 무효화될 수 있음 |
| OutOfSync + Degraded | 다르고, 상태도 나쁨 | 실제 장애 또는 잘못된 sync |

특히 `OutOfSync + Healthy`가 중요합니다. 어떤 필드가 왜 다른지 확인하지 않고 `selfHeal`로 교정하면, 서비스는 Healthy인데도 방금 적용한 임시 조치가 사라집니다. 운영 절차에는 "드리프트가 감지되면 무엇을 되돌릴지"를 판단하는 단계가 반드시 있어야 합니다.

---

## 2. Argo CD는 드리프트를 어떻게 계산하는가

### 2.1 세 컴포넌트의 역할 분담

Argo CD 공식 아키텍처 문서는 컴포넌트별 책임을 다음과 같이 나눕니다.

- **API Server** — Web UI, CLI, CI/CD가 쓰는 gRPC/REST API를 노출하고 애플리케이션 관리·상태 보고, sync·rollback 같은 오퍼레이션 호출, 저장소·클러스터 자격 증명 관리, 인증/RBAC, Git 웹훅 이벤트 수신을 담당합니다.
- **Repository Server** — 저장소의 로컬 캐시를 유지하며, 저장소 URL·리비전(커밋, 태그, 브랜치)·애플리케이션 경로·템플릿 파라미터(Helm values 등)를 입력으로 받아 Kubernetes 매니페스트를 생성해 돌려줍니다.
- **Application Controller** — Kubernetes 컨트롤러로, 실행 중인 애플리케이션을 지속적으로 모니터링하면서 라이브 상태와 저장소에 정의된 원하는 상태를 비교합니다. `OutOfSync`를 감지하고 선택적으로 교정하며, PreSync/Sync/PostSync 같은 라이프사이클 훅 호출도 책임집니다.

즉 "Git 읽기"는 repo-server가, "클러스터 상태 읽기와 비교"는 application-controller가 합니다. 그래서 diff가 이상할 때는 어느 컴포넌트가 만든 결과인지부터 구분하는 것이 빠릅니다. 예를 들어 Helm 렌더링 결과가 매번 달라지는 문제는 repo-server 쪽(차트 템플릿) 문제이고, 클러스터의 필드가 다르게 보이는 문제는 controller의 비교 전략 문제입니다.

### 2.2 감지 주기 — 120초 + 최대 60초 지터, 그리고 웹훅과 수동 refresh

Argo CD가 Git 저장소의 변경을 확인하는 주기는 `argocd-cm` ConfigMap의 `timeout.reconciliation`과 `timeout.reconciliation.jitter`로 정해집니다. 공식 FAQ는 기본값을 `timeout.reconciliation: 120s`, `timeout.reconciliation.jitter: 60s`로 설명하며, 이는 평균적으로 120초에 최대 60초의 무작위 지연이 더해져 최대 3분 주기로 Git을 폴링한다는 뜻입니다. 지터가 있는 이유는 애플리케이션이 많은 클러스터에서 모든 앱이 같은 순간에 refresh를 요청해 repo-server에 부하가 몰리는 것을 막기 위해서입니다.

자동 동기화 문서는 같은 맥락을 조금 다르게 적습니다. "자동 sync 간격은 `argocd-cm`의 `timeout.reconciliation` 값으로 결정되며 기본 120초에 최대 3분까지 60초의 지터가 더해진다"는 식입니다. 어느 표현이든 핵심은 같습니다. **Git 커밋이 클러스터에 반영되기까지 기본 설정에서는 최대 3분가량의 지연이 있을 수 있고, 이 지연은 문서화된 기본값이지 장애가 아닙니다.**

폴링 외에 두 가지 경로가 더 있습니다.

- **Git 웹훅** — 저장소에 push가 들어오면 Argo CD API Server가 웹훅 이벤트를 받아 해당 애플리케이션 refresh를 즉시 트리거합니다. API Server가 "Git webhook events의 listener/forwarder" 역할을 한다고 아키텍처 문서가 명시합니다.
- **수동 refresh** — CLI의 `argocd app get <APP> --refresh`는 애플리케이션 데이터를 새로 고치고, `--hard-refresh`는 대상 매니페스트 캐시까지 함께 무효화합니다. `argocd app diff`에도 같은 `--hard-refresh` 플래그가 있습니다.

`timeout.reconciliation`을 0으로 두면 자동 폴링이 완전히 꺼지고 웹훅이나 수동 refresh로만 변경을 감지합니다. 공식 FAQ는 웹훅 실패·오설정 위험이 있어 권장하지 않으며, 성능이 필요하면 0 대신 `15m`, `1h`처럼 간격을 늘리는 편을 권합니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  # 기본값: 120초 + 최대 60초 지터. 느리면 줄이고, repo-server 부하가 크면 늘린다
  timeout.reconciliation: 120s
  timeout.reconciliation.jitter: 60s
```

### 2.3 차이 계산 전략 세 가지 — Legacy, Structured-Merge(단종), Server-Side Diff

Argo CD가 "원하는 상태와 라이브 상태가 다르다"고 판단하는 알고리즘은 하나가 아닙니다. 공식 "Diff Strategies" 문서는 세 가지 전략을 설명합니다.

| 전략 | 계산 방식 | 상태 | 쓰이는 조건 |
|---|---|---|---|
| Legacy (기본) | 라이브 상태, 원하는 상태, 마지막 적용 설정(`last-applied-configuration` 어노테이션)을 이용한 3-way diff | 기본 전략 | 기본값. `ServerSideApply` 옵션을 켜지 않은 앱 |
| Structured-Merge Diff | Kubernetes의 `structured-merge-diff` 라이브러리로 필드 소유권(field ownership) 기반 비교 | **단종(Discontinued)** | 예전에 `ServerSideApply` sync 옵션을 켜면 자동 적용됐으나 Server-Side Diff로 대체됨 |
| Server-Side Diff | 리소스마다 Server-Side Apply를 **dry-run 모드**로 실행해 예측되는 라이브 상태를 만들고, 이를 현재 라이브 상태와 비교 | **Stable (v3.1.0부터)** | `ServerSideApply=true` sync 옵션을 켜면 자동 사용. 어노테이션·컨트롤러 설정으로 명시적으로 켤 수도 있음 |

Structured-Merge Diff가 단종된 이유는 공식 문서에 따르면 "CRD가 기본값(default values)을 정의하는 경우 diff를 계산하는 데 어려움이 있었다"는 점입니다.

Server-Side Diff의 장점은 Kubernetes Admission Controller가 diff 계산에 참여한다는 것입니다. 예를 들어 validation 웹훅이 리소스를 거부하면, 그 사실이 sync 단계가 아니라 **diff 단계**에서 Argo CD에 전달됩니다. 다만 문서는 두 가지 한계를 명시합니다.

- **새 리소스 생성 시에는 Server-Side Diff를 수행하지 않습니다.** 클러스터에 아직 없는 리소스는 비교 대상이 없으므로 더 가벼운 비교를 하고, 그 결과 이 경우에는 diff 단계에서 validation 웹훅이 실행되지 않습니다.
- **mutation 웹훅이 만든 변경은 기본적으로 diff에 포함되지 않습니다.** 포함하려면 `argocd.argoproj.io/compare-options: IncludeMutationWebhook=true` 어노테이션을 추가해야 하며, 이 어노테이션은 Server-Side Diff가 켜져 있을 때만 효력이 있습니다.

Server-Side Diff는 성능을 위해 결과를 캐시하고, 다음 경우에만 Kubernetes API로 새로운 dry-run 요청을 보냅니다. (1) 애플리케이션 refresh 또는 hard-refresh 요청, (2) 대상 저장소에 새 리비전(단, `manifest-generate-paths` 어노테이션이 있고 그 경로에 변경이 없으며 매니페스트가 같고 Secret을 관리하지 않는 경우는 캐시 유효), (3) 애플리케이션 spec 변경, (4) 라이브 상태의 리소스 `resourceVersion` 변경.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-api
  annotations:
    argocd.argoproj.io/compare-options: ServerSideDiff=true
spec:
  # ... 생략 ...
  syncPolicy:
    syncOptions:
      - ServerSideApply=true
```

전체 애플리케이션에 한 번에 켜려면 `argocd-cmd-params-cm`에 `controller.diff.server.side: "true"`를 넣고 `argocd-application-controller`를 재시작합니다. 전역으로 켜 둔 상태에서 특정 앱만 Legacy로 되돌리려면 같은 어노테이션에 `ServerSideDiff=false`를 주면 됩니다.

### 2.4 리소스 소유 추적 — 어떤 리소스가 이 앱의 것인가

드리프트를 계산하려면 먼저 "어떤 리소스가 이 애플리케이션의 소유인가"를 정해야 합니다. Argo CD는 이를 리소스 추적(tracking)으로 해결하며, 공식 "Resource Tracking" 문서는 세 가지 방식과 기본값을 정의합니다.

| 방식 | 식별자 | 특징 |
|---|---|---|
| `annotation` (기본) | `argocd.argoproj.io/tracking-id` 어노테이션 | 다른 도구와 충돌하지 않고 소유권이 모호해지지 않음 |
| `annotation+label` | 추적은 어노테이션, `app.kubernetes.io/instance` 라벨은 정보용 | Argo CD가 관리하지만 다른 도구가 instance 라벨을 읽어야 하는 경우 |
| `label` | `app.kubernetes.io/instance` 라벨 | 라벨 값이 63자로 잘리고, Helm 차트·오퍼레이터가 같은 라벨을 쓰면 소유권이 섞일 수 있음 |

기본 어노테이션 방식에서 추적 ID는 `my-app:apps/Deployment:default/my-deployment`처럼 애플리케이션 이름, 그룹/종류, 네임스페이스/이름을 조합한 값입니다. 문서에는 흥미로운 예외가 하나 있습니다. 바로 **비자기참조(non self-referencing) 어노테이션**입니다. 추적 어노테이션에 적힌 이름·네임스페이스·그룹·종류가 그 리소스 자신과 맞지 않으면, Argo CD는 그 리소스를 애플리케이션 sync 상태에 반영하지도, prune 대상으로 표시하지도 않습니다. 예를 들어 HNC 같은 도구가 리소스를 다른 네임스페이스로 복사한 경우 복사본이 앱 상태를 흔들지 않게 하려는 장치입니다.

추적 방식은 `argocd-cm`의 `resourceTrackingMethod`로 선택하고, 라벨을 쓸 때는 `application.instanceLabelKey`로 라벨 키를 바꿀 수 있습니다. 한 클러스터에 Argo CD 인스턴스를 여러 개 운영한다면 `installationID`를 설정해 각 인스턴스가 관리하는 리소스에 `argocd.argoproj.io/installation-id` 어노테이션을 붙이게 합니다.

---

## 3. OutOfSync가 계속 남을 때 — 오탐과 `ignoreDifferences`

### 3.1 sync 직후에도 `OutOfSync`가 되는 공식적인 이유들

공식 "Diffing Customization" 문서는 "성공적으로 sync한 직후에도 애플리케이션이 `OutOfSync`일 수 있다"며 다음 원인을 나열합니다.

- 매니페스트에 Kubernetes 스펙에 없는 알 수 없는 필드가 들어 있어, 라이브 상태를 조회할 때 그 필드가 버려지면서 차이가 남.
- prune을 끈 상태로 sync해서, 삭제돼야 할 리소스가 아직 남아 있음.
- 컨트롤러나 **mutating 웹훅**이 객체를 제출한 뒤 값을 바꿈.
- Helm 차트가 `randAlphaNum` 같은 템플릿 함수를 써서 `helm template`을 부를 때마다 값이 달라짐.
- HPA 컨트롤러가 `spec.metrics` 순서를 특정 순서로 재정렬함(Kubernetes issue #74099). 문서는 Git에서 `spec.metrics`를 컨트롤러가 선호하는 순서로 정렬하라고 안내합니다.

여기에 Kubernetes가 값을 정규화(normalization)하면서 생기는 차이도 있습니다. FAQ는 리소스 limits/requests 같은 단위 값에서 `1000m`이 `1`로, `0.1`이 `100m`로, `3072Mi`가 `3Gi`로, `3072`가 문자열 `"3072"`로 바뀌는 예를 듭니다. Argo CD는 Git에서 생성한 매니페스트와 클러스터에서 정규화된 값을 비교하므로, 이 둘이 다르게 보이면 `OutOfSync`가 됩니다.

### 3.2 `ignoreDifferences` — 앱 단위로 특정 필드의 차이를 무시하기

공식 문서는 문제 리소스의 차이를 무시하도록 애플리케이션 단위(`spec.ignoreDifferences`)와 시스템 단위(`argocd-cm`의 `resource.customizations`) 설정을 제공합니다. 앱 단위에서는 세 가지 방법을 쓸 수 있습니다.

- `jsonPointers` — RFC6902 JSON Pointer 경로
- `jqPathExpressions` — JQ 경로 식(리스트 요소를 내용 기준으로 지목할 때)
- `managedFieldsManagers` — 라이브 리소스의 `metadata.managedFields`에 기록된 특정 매니저가 소유한 필드 전체

`group` 필드에는 버전을 뺀 Kubernetes API 그룹을 적습니다. 경로에 슬래시(`/`)가 들어가면 `~1`로 치환합니다(예: `/metadata/labels/node-role.kubernetes.io~1worker`). 특정 이름·네임스페이스로 좁힐 수도 있습니다.

```yaml
spec:
  ignoreDifferences:
    # HPA가 관리하는 replicas는 Git 값과 다르게 보이는 것이 정상
    - group: apps
      kind: Deployment
      name: order-api
      namespace: order-api
      jsonPointers:
        - /spec/replicas
    # HPA 컨트롤러가 순서를 재정렬하는 spec.metrics
    - group: autoscaling
      kind: HorizontalPodAutoscaler
      jqPathExpressions:
        - .spec.metrics[]?
    # kube-controller-manager가 소유한 필드는 비교에서 제외
    - group: '*'
      kind: '*'
      managedFieldsManagers:
        - kube-controller-manager
```

시스템 단위 설정은 모든 애플리케이션에 공통으로 적용됩니다. 예를 들어 모든 앱에서 `kube-controller-manager`가 소유한 필드와 `/spec/replicas`를 무시하려면 `argocd-cm`에 다음처럼 넣습니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  resource.customizations.ignoreDifferences.all: |
    managedFieldsManagers:
      - kube-controller-manager
    jsonPointers:
      - /spec/replicas
  resource.compareoptions: |
    # status 필드 diff 비활성화: all(기본) | crd | none
    ignoreResourceStatusField: all
    # Aggregated ClusterRole의 rules 변경을 드리프트로 감지하지 않음
    ignoreAggregatedRoles: true
```

`status` 필드는 컨트롤러가 현재 상태를 기록하는 곳이라 원하는 상태로 적용할 수 없으므로, 많은 리소스에서 Git/Helm 매니페스트에 들어 있으면 diff에서 무시하는 것이 기본(`all`)입니다. CRD에 `status`를 커밋하는 관행이 있다면 `crd`를 쓰도록 문서는 권합니다. CRD가 Kubernetes 내장 타입을 재사용해 직렬화 형식이 달라지는 경우(예: `argoproj.io/Rollout`의 `resources.requests.cpu: 100m` → `0.1`)에는 `resource.customizations.knownTypeFields.<group>_<Kind>`에 `spec.template.spec` → `core/v1/PodSpec` 같은 매핑을 등록합니다.

JQ 경로 식은 기본 1초 제한이 있어 복잡한 식이 "JQ patch execution timed out"으로 실패하면 `argocd-cmd-params-cm`의 `ignore.normalizer.jq.timeout`을 `5s`처럼 늘릴 수 있습니다.

### 3.3 무시한 차이를 sync 단계에서도 존중하기 — `RespectIgnoreDifferences`

`ignoreDifferences`는 기본적으로 **diff(비교) 단계에만** 쓰입니다. sync 단계에서는 원하는 상태를 그대로 적용하며, 패치는 라이브 상태·원하는 상태·`last-applied-configuration` 어노테이션의 3-way merge로 계산됩니다. 그래서 "비교에서는 무시했는데 sync를 누르면 내려가 버리는" 상황이 생깁니다. 이를 막는 sync 옵션이 `RespectIgnoreDifferences=true`입니다.

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true
```

이 옵션은 sync 전에 원하는 상태를 미리 패치해 클러스터에 적용하는 방식이며, **리소스가 이미 클러스터에 존재할 때만** 효력이 있습니다. 애플리케이션을 처음 만들 때처럼 라이브 상태가 없으면 원하는 상태가 그대로 적용됩니다.

애플리케이션 spec을 건드릴 수 없는 팀이라면 리소스 매니페스트에 `argocd.argoproj.io/ignore-differences` 어노테이션을 직접 붙일 수 있습니다. 이 어노테이션은 YAML로 `jsonPointers` 목록을 받으며 `spec.ignoreDifferences`와 병합됩니다. 다만 문서는 이 어노테이션이 **JSON Pointer만 지원**하고 JQ 경로 식과 managedFieldsManagers 제외는 지원하지 않는다고 명시합니다.

### 3.4 잦은 리소스 변경으로 reconcile이 폭주할 때

모니터링 에이전트나 오퍼레이터가 초 단위로 status를 갱신하는 리소스가 있으면, Argo CD는 그 변경을 감지해 애플리케이션을 계속 refresh합니다. 공식 "Reconcile Optimization" 문서는 기본적으로 애플리케이션에 속한 리소스가 바뀔 때마다 refresh가 일어나며, 컨트롤러가 주기적으로 리소스를 갱신하면 `argocd-application-controller`의 CPU 사용이 높아진다고 설명합니다.

Argo CD는 기본적으로 `resource.ignoreResourceUpdatesEnabled: true`이고, `generation`, `resourceVersion`, `managedFields` 메타데이터 필드는 모든 리소스에서 항상 무시합니다. 여기에 더해 특정 필드의 업데이트를 무시하도록 `argocd-cm`에 `resource.customizations.ignoreResourceUpdates.<group>_<Kind>`를 정의할 수 있습니다. 무시된 업데이트는 리소스의 헬스 상태가 바뀌지 않는 한 애플리케이션 reconcile을 트리거하지 않습니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  resource.customizations.ignoreResourceUpdates.external-secrets.io_ExternalSecret: |
    jsonPointers:
      - /status/refreshTime
  resource.compareoptions: |
    # 기본값(true): 시스템 수준 ignoreDifferences를 리소스 업데이트 무시에도 적용
    ignoreDifferencesOnResourceUpdates: true
```

어떤 리소스가 refresh를 유발하는지 찾을 때는 application-controller 로그에서 `"Requesting app refresh caused by object update"` 문장을 검색해 `api-version`과 `kind`별로 세어 보라고 문서는 안내합니다.

---

## 4. 자동 교정(`selfHeal`)과 안전장치

### 4.1 `automated` sync policy의 필드와 동작 규칙

자동 동기화는 Git의 원하는 매니페스트와 클러스터 라이브 상태의 차이를 감지했을 때 Argo CD가 스스로 sync를 수행하는 기능입니다. 문서가 정의한 주요 필드는 `enabled`, `prune`, `selfHeal`, `allowEmpty`, `retry`입니다. Application CRD는 `spec.syncPolicy.automated.enabled`로 자동 sync를 명시적으로 켜고 끌 수 있으며, 이 값이 `null`이면 켜진 것으로 간주합니다. `enabled: false`이면 `prune`, `selfHeal`, `allowEmpty`를 설정해 두어도 컨트롤러는 자동 sync를 건너뜁니다.

동작 규칙은 문서에 다음과 같이 명시되어 있습니다.

- 자동 sync는 애플리케이션이 `OutOfSync`일 때만 수행됩니다. `Synced`이거나 오류 상태면 시도하지 않습니다.
- **같은 커밋 SHA와 애플리케이션 파라미터 조합에는 한 번만** sync를 시도합니다. 직전 성공한 sync가 같은 SHA·파라미터였다면 `selfHeal`이 켜져 있지 않은 한 다시 시도하지 않습니다.
- `selfHeal: true`이면 self-heal 타임아웃(기본 5초, `argocd-application-controller`의 `--self-heal-timeout-seconds` 플래그) 뒤에 다시 sync를 시도합니다.
- 같은 SHA·파라미터에 대한 직전 sync 시도가 **실패**했다면 자동 sync는 재시도하지 않습니다. 이때는 sync policy의 `retry` 설정(지수 백오프, `limit`, `backoff.duration`, `backoff.factor`, `backoff.maxDuration`)이 필요합니다.
- **자동 sync가 켜진 애플리케이션에는 rollback을 수행할 수 없습니다.**

여기에 문서가 따로 강조하는 함정이 있습니다. `selfHeal`을 끄더라도 **멀티 소스(multi-source) 애플리케이션에서는 라이브 클러스터의 변경이 유지된다는 보장이 없습니다.** 한 소스는 그대로여도 다른 소스가 바뀌면 auto-sync가 트리거되기 때문입니다. 이런 경우에는 차라리 auto-sync 자체를 끄라고 문서는 안내합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-api
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: order-service
  source:
    repoURL: https://github.com/example/k8s-manifests.git
    targetRevision: main
    path: apps/order-api/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: order-api
  syncPolicy:
    automated:
      enabled: true
      # Git에서 사라진 리소스의 자동 삭제는 기본 비활성. 필요할 때만 켠다
      prune: false
      # 라이브 변경을 Git 상태로 되돌린다
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
      - PruneLast=true
      - RespectIgnoreDifferences=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
    managedNamespaceMetadata:
      labels:
        pod-security.kubernetes.io/enforce: restricted
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

`finalizers`의 `resources-finalizer.argocd.argoproj.io`는 애플리케이션을 삭제할 때 관리 리소스까지 연쇄 삭제(cascading delete)하게 하는 표준 finalizer입니다. 이 finalizer가 없으면 애플리케이션만 지워지고 리소스는 클러스터에 남습니다.

### 4.2 prune이 위험한 이유와 여섯 가지 안전장치

자동 sync의 `prune`은 Git에서 사라진 리소스를 클러스터에서도 지웁니다. 공식 문서는 **기본값이 `false`인 것을 안전장치**라고 설명합니다. prune을 켜면 다음과 같은 위험이 생기므로, 이에 대응하는 장치를 함께 알아 두어야 합니다.

| 장치 | 설정 위치 | 효과 |
|---|---|---|
| `prune: false` (기본) | `spec.syncPolicy.automated` | 자동 prune 안 함. 수동 sync에서 prune 체크 시에만 삭제 |
| `allowEmpty: false` (기본) | `spec.syncPolicy.automated` | 대상 리소스가 하나도 없을 때 prune로 전부 지워지는 사고를 방지. 허용하려면 `allowEmpty: true` |
| `Prune=false` | 리소스 어노테이션 `argocd.argoproj.io/sync-options` | 특정 리소스를 prune 대상에서 제외. 리소스에 건 옵션이 앱 정책보다 우선 |
| `Prune=confirm` | 리소스 어노테이션 또는 `syncOptions` | Namespace 같은 중요한 리소스를 지우기 전에 수동 확인 요구. `argocd.argoproj.io/deletion-approved: <ISO 시각>` 어노테이션 또는 UI/CLI 확인으로 승인하며, 확인 전까지 sync는 Syncing 상태로 남음 |
| `PruneLast=true` | `syncOptions` 또는 리소스 어노테이션 | prune을 다른 리소스 배포·헬스 확인·모든 wave가 끝난 뒤 마지막 암묵적 wave로 미룸 |
| `PrunePropagationPolicy` | `syncOptions` | extraneous 리소스 삭제 시 전파 정책(기본 `foreground`, `background`·`orphan` 가능) |
| `FailOnSharedResource=true` | `syncOptions` | 다른 Application이 이미 적용한 리소스를 발견하면 sync를 실패시킴 |
| `Delete=false` / `Delete=confirm` | 리소스 어노테이션 | 앱 삭제 시 리소스 정리에서 제외하거나 확인을 요구(PVC 보존 등) |

한 가지 주의점이 있습니다. `Prune=false`를 건 리소스가 Git에서 사라지면 Argo CD는 "이 리소스는 prune돼야 한다"고 기대하므로 애플리케이션은 `OutOfSync`로 남습니다. 문서는 이 경우 `argocd.argoproj.io/compare-options: IgnoreExtraneous` 어노테이션과 함께 쓰라고 권합니다. `IgnoreExtraneous`는 sync 상태에서만 리소스를 제외하며, 그 리소스의 헬스가 나빠지면 앱의 헬스는 여전히 나빠질 수 있다고 문서는 명시합니다.

### 4.3 syncOptions — sync 단계의 동작을 바꾸는 스위치

`spec.syncPolicy.syncOptions` 또는 리소스별 `argocd.argoproj.io/sync-options` 어노테이션(여러 개는 쉼표로 연결)으로 sync 동작을 조정합니다. 드리프트 대응에서 자주 쓰는 항목은 다음과 같습니다.

| 옵션 | 하는 일 | 주의점 |
|---|---|---|
| `ApplyOutOfSyncOnly=true` | OutOfSync인 리소스만 적용 | 리소스가 수천 개인 앱에서 sync 시간과 API 서버 부하, `status.operationState.syncResult.resources` 크기를 줄임. Sync Hook은 여전히 실행되고 이력도 기록됨 |
| `ServerSideApply=true` | `kubectl apply --server-side --force-conflicts`로 적용 | `last-applied-configuration` 어노테이션(262144바이트 제한)을 쓰지 않음. Server-Side Diff가 자동으로 켜짐 |
| `Replace=true` | `kubectl replace`/`create`로 적용 | 파괴적일 수 있음. `ServerSideApply=true`보다 우선순위가 높음 |
| `Force=true` | 리소스를 삭제 후 재생성 | `Replace=true` 또는 클라이언트 사이드 적용일 때만 유효. `ServerSideApply=true`에서는 무시되고 `--force-conflicts`로 적용됨 |
| `RespectIgnoreDifferences=true` | sync 단계에서도 `ignoreDifferences` 적용 | 라이브 리소스가 이미 있을 때만 효력 |
| `CreateNamespace=true` | `destination.namespace` 네임스페이스가 없으면 생성 | `managedNamespaceMetadata`로 라벨·어노테이션 지정 가능 |
| `Validate=false` | 스키마 검증을 건너뜀 | 부분 YAML 패치(예: `replicas`만 담은 Deployment)를 Server-Side Apply로 보낼 때 함께 씀 |
| `SkipDryRunOnMissingResource=true` | 아직 클러스터에 없는 CRD 타입에 대한 dry-run 생략 | CRD를 다른 컨트롤러가 만드는 경우(예: Gatekeeper)에 유용 |

또 하나의 운영 팁으로, 문서는 `ServerSideApply`로 클라이언트 사이드 적용에서 서버 사이드 적용으로 옮길 때 **Client-Side Apply Migration** 기능이 기본 활성화되어 있어, 기존 클라이언트 사이드 적용 매니저의 필드 소유권을 `argocd-controller` 매니저로 이전한다고 설명합니다. 끄려면 `ClientSideApplyMigration=false`를 줍니다.

### 4.4 Sync Window — 자동 교정을 허용 시간대로 묶기

`Sync Window`는 sync가 허용되거나 차단되는 시간대를 AppProject 수준에서 정의합니다. `kind`(`allow` 또는 `deny`), cron 형식의 `schedule`, `duration`, 그리고 `applications`·`namespaces`·`clusters` 선택자로 정의하며, 선택자를 여러 개 쓰면 기본적으로 OR로 결합되고 와일드카드가 됩니다.

적용 규칙은 문서에 다음과 같이 명시되어 있습니다.

- 매칭되는 window가 없으면 모든 sync가 허용됩니다.
- `allow` window가 하나라도 매칭되면, 활성 `allow` window가 있을 때만 sync가 허용됩니다.
- `deny` window가 활성화되면 모든 sync가 거부됩니다.
- 활성 `allow`와 활성 `deny`가 동시에 있으면 **`deny`가 `allow`를 덮어씁니다.**
- window는 자동 sync와 수동 sync 모두에 적용되지만, 수동 sync에 대한 예외(override)를 허용할 수 있습니다.

`syncOverrun` 옵션을 켜면 window 경계를 넘겨 실행 중인 sync를 계속 진행할 수 있습니다. `deny` window에 켜면 window 시작 전에 시작된 sync는 완료까지 허용하고 새 sync는 막습니다. `allow` window에 켜면 window 안에서 시작된 sync가 window가 끝난 뒤에도 계속됩니다. 문서는 모든 활성 `deny` window에 `syncOverrun`이 켜져 있어야 overrun이 허용된다고 명시합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: order-service
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/example/k8s-manifests.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: order-api
  # 고아 리소스 모니터링(5.5절)
  orphanedResources:
    warn: true
    ignore:
      - kind: ConfigMap
        name: kube-root-ca.crt
  syncWindows:
    # 주간에는 허용
    - kind: allow
      schedule: "0 7 * * 1-5"
      duration: 13h
      applications:
        - "order-*"
      manualSync: true
      syncOverrun: true
    # 야간에는 자동 sync 차단(수동 sync는 override 가능)
    - kind: deny
      schedule: "0 20 * * *"
      duration: 11h
      applications:
        - "order-*"
      manualSync: true
```

### 4.5 환경별 권장 조합

아래 표는 공식 문서의 동작 규칙에서 출발한 설계용 권장안이며, 문서가 특정 조합을 "정답"으로 prescribe한 것은 아닙니다. 팀이 수동 변경을 어떻게 다룰지에 따라 정책이 달라질 수 있습니다.

| 환경 | autoSync | selfHeal | prune | 보완 장치 |
|---|---|---|---|---|
| 개발/스테이징 | 켬 | 켬 | 켬(`allowEmpty: false`) | `PruneLast=true`, `FailOnSharedResource=true` |
| 운영(표준) | 켬 | 켬 | 끔 또는 `Prune=confirm` | `Sync Window`로 야간 차단, `ApplyOutOfSyncOnly=true`, `RespectIgnoreDifferences=true` |
| 운영(변경 통제 강함) | 끔 | — | 수동 | `OutOfSync` 알림과 diff 게이트(5장)로 승인 후 sync. 멀티 소스 앱은 autoSync 자체를 끔 |

주의할 점은 아직 `selfHeal`을 켜지 않은 앱이다. 공식 문서는 "기본적으로 라이브 클러스터에 가해진 변경은 자동 sync를 트리거하지 않는다"고 명시합니다. 즉 auto-sync만 켜고 `selfHeal`을 꺼 두면, Git 커밋은 반영되지만 클러스터의 수동 변경은 그대로 남고 `OutOfSync`만 계속 표시됩니다. 이 차이를 모르면 "자동 동기화를 켰는데 왜 안 되돌아가죠?"라는 질문이 반복됩니다.

---

## 5. 감지 결과를 운영에 연결하기 — diff, 알림, 고아 리소스

### 5.1 CLI로 드리프트를 검증하는 명령들

`argocd app diff`는 대상 상태와 라이브 상태를 비교해 차이를 출력합니다. 공식 명령 문서는 종료 코드를 명시합니다. **일반 오류는 2, 차이가 발견되면 1, 차이가 없으면 0**입니다. 기본적으로 차이가 있으면 비정상 종료 코드가 반환되며(`--exit-code` 기본 true), `--diff-exit-code`로 차이 시 코드를 바꿀 수 있습니다. 문서에는 "Kubernetes Secrets는 이 diff에서 무시된다"는 점도 적혀 있습니다.

```bash
# 현재 차이 확인 (캐시 무시하고 매니페스트까지 다시 생성)
argocd app diff order-api --hard-refresh

# Server-Side Diff 방식으로 비교
argocd app diff order-api --server-side-diff

# 로컬 작업 디렉터리와 라이브 상태 비교 (CI에서 유용)
argocd app diff order-api --local ./manifests/overlays/prod

# 로컬에 Helm 플러그인·Kustomize 컴포넌트가 없으면 repo-server에서 렌더링
argocd app diff order-api --local ./manifests --local-repo-root . --server-side-generate

# 상태 확인과 대기
argocd app get order-api --refresh
argocd app wait order-api --sync --health --timeout 300
argocd app sync order-api --dry-run
```

`argocd app sync --dry-run`은 "클러스터에 영향을 주지 않고 적용 결과를 미리 보는" 플래그입니다. `argocd app wait`는 `--sync`(동기화 완료), `--health`(헬스 정상), `--operation`(대기 중 오퍼레이션 종료), `--timeout`을 조합해 CI에서 배포 완료를 기다릴 때 씁니다.

### 5.2 CI 파이프라인에서 diff 게이트로 쓰기

`argocd app diff`의 종료 코드는 그대로 배포 게이트로 쓸 수 있습니다. 아래는 설명용 예시 스크립트입니다. 실제 CI에서는 `argocd login`이나 `ARGOCD_AUTH_TOKEN` 같은 인증 설정이 먼저 필요합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

APP="order-api"
set +e
argocd app diff "$APP" --hard-refresh --exit-code > /tmp/argocd-diff.txt 2>&1
CODE=$?
set -e

case $CODE in
  0) echo "변경 없음 — 배포할 내용이 없습니다" ;;
  1) echo "Git과 클러스터에 차이 발견:"; cat /tmp/argocd-diff.txt ;;
  *) echo "diff 계산 실패(오류 코드 $CODE):"; cat /tmp/argocd-diff.txt; exit 2 ;;
esac
```

여기서 주의할 점은 diff의 종료 코드 1이 "드리프트"인지 "아직 반영되지 않은 새 커밋"인지 스크립트가 구분하지 못한다는 것입니다. 운영에서는 차이의 목록을 사람이 보거나, sync 이후 `argocd app wait --sync --health`로 결과를 확인하는 단계를 함께 두는 편이 안전합니다. 그리고 diff 결과의 Secrets 무시 성질 때문에 Secret 값의 드리프트는 이 게이트로 잡히지 않습니다.

### 5.3 Prometheus 지표로 드리프트를 감시하기

Argo CD 공식 Metrics 문서에 따르면 application-controller의 지표는 `argocd-metrics:8082/metrics` 엔드포인트에서 수집됩니다. 드리프트 감시에 직접 쓰이는 지표는 다음과 같습니다.

| 지표 | 타입 | 의미 |
|---|---|---|
| `argocd_app_info` | gauge | 애플리케이션 정보. `sync_status`, `health_status`, `hydrator_status` 같은 라벨로 상태를 담음 |
| `argocd_app_orphaned_resources_count` | gauge | 애플리케이션별 고아 리소스 수 |
| `argocd_app_reconcile` | histogram | 애플리케이션 reconcile 성능(초) |
| `argocd_app_condition` | gauge | 애플리케이션 status에 현재 존재하는 조건 |

예를 들어 `argocd_app_info{sync_status="OutOfSync"}`가 15분 이상 유지되는 애플리케이션을 찾는 식의 PromQL로 "영구 드리프트"를 잡을 수 있습니다. 다만 어떤 알림 규칙과 임계값을 쓸지는 팀이 정할 일이며, 같은 `OutOfSync`라도 실제 드리프트인지 오탐인지 지표만으로는 구분되지 않습니다(3장의 `ignoreDifferences`로 오탐을 먼저 줄이는 것이 순서입니다).

### 5.4 Argo CD Notifications로 상태 변화를 받기

Argo CD Notifications는 `argocd-notifications-cm` ConfigMap에 트리거와 템플릿을 정의하고, 구독(subscriptions)으로 어느 애플리케이션의 어느 트리거를 어디로 보낼지 정합니다. 공식 문서의 트리거 예시에는 `app.status.sync.status == 'Unknown'`일 때 발송하는 `on-sync-status-unknown`이 있습니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  trigger.on-sync-status-unknown: |
    - when: app.status.sync.status == 'Unknown'
      send: [app-sync-status]
  trigger.sync-drift-detected: |
    # 예시: OutOfSync가 10분 넘게 지속될 때만 발송(문서의 oncePer/시간 비교 함수를 조합)
    - when: app.status.sync.status == 'OutOfSync'
      send: [app-sync-status]
  template.app-sync-status: |
    message: |
      Application {{.app.metadata.name}} sync status is {{.app.status.sync.status}}.
```

문서는 트리거 조건이 "플래핑"할 때 알림이 과도하게 발생할 수 있으며, `oncePer` 같은 설정으로 애플리케이션 필드가 바뀔 때만 알림을 보내도록 제한할 수 있다고 설명합니다. 기본 제공 트리거 목록에는 `on-sync-status-unknown`, `on-sync-running`, `on-sync-succeeded` 등이 포함됩니다. 운영에서는 "OutOfSync가 일정 시간 이상 유지될 때"만 보내도록 조건을 다듬는 것이 경고 피로를 줄이는 방향입니다.

### 5.5 고아 리소스(Orphaned Resources) 모니터링

고아 리소스는 "어떤 Argo CD Application에도 속하지 않는 최상위 네임스페이스 리소스"입니다. Argo CD는 AppProject의 `spec.orphanedResources.warn: true`로 이 모니터링을 켜면, 해당 프로젝트의 Application이 대상 네임스페이스에 고아 리소스를 가진 경우 경고를 표시하고, UI에서 "Show Orphaned" 필터로 확인·삭제할 수 있게 합니다. 경고는 끄고(`warn: false`) UI에서만 보게 할 수도 있습니다.

모든 리소스가 고아로 취급되지는 않습니다. 공식 문서는 다음을 "절대 고아로 간주하지 않는다"고 명시합니다.

- 프로젝트에서 거부된 네임스페이스 리소스(보통 클러스터 관리자가 관리)
- 이름이 `default`인 ServiceAccount와 그에 자동 생성된 ServiceAccountToken
- `default` 네임스페이스의 이름이 `kubernetes`인 Service
- 모든 네임스페이스의 이름이 `kube-root-ca.crt`인 ConfigMap

cert-manager가 만든 Secret처럼 다른 오퍼레이터가 자동 생성하는 리소스는 고아로 보이므로, `spec.orphanedResources.ignore`에 Group·Kind·Name(이름은 glob 가능)을 적어 제외합니다. 또 문서는 "고아 리소스 모니터링은 성능에 영향을 준다"며, Argo CD가 관리하지 않는 리소스가 많은 네임스페이스(예: `kube-system`)를 모니터링하면 인스턴스에 큰 부담이 될 수 있으니 범위가 잘 정해진 네임스페이스의 프로젝트에만 켜라고 경고합니다.

클러스터 전체에서 특정 그룹·종류를 비교 대상에서 아예 빼고 싶다면 `argocd-cm`의 `resource.exclusions`를 씁니다. 문서는 `events.k8s.io`와 `metrics.k8s.io`가 기본적으로 제외된다고 적고 있습니다.

---

## 6. 실무 함정 체크리스트

### 6.1 증상별 원인과 대응

| 증상 | 흔한 원인 | 대응 |
|---|---|---|
| sync 직후 계속 `OutOfSync` | mutating 웹훅 주입, Helm `randAlphaNum`, 기본값/정규화 차이, `spec.metrics` 재정렬 | `ignoreDifferences`(jsonPointers/jqPathExpressions/managedFieldsManagers)와 `resource.customizations`로 차이를 명시적으로 무시 |
| 수동 `kubectl edit` 후 몇 초 만에 원복 | `selfHeal: true` | 장애 대응 절차에 "변경 전 Git 커밋"을 넣거나, `Sync Window`·`autoSync` 조정. 의도적 드리프트라면 Git에 반영 |
| `selfHeal`을 껐는데도 가끔 원복 | 멀티 소스 앱에서 다른 소스 변경이 auto-sync를 트리거 | 문서 안내대로 auto-sync 자체를 끄거나 소스를 분리 |
| `prune` 켰더니 리소스가 사라짐 | Git에서 매니페스트가 빠졌거나 렌더링이 비었음 | `allowEmpty: false` 유지, `Prune=confirm`, `PruneLast=true`, `Prune=false`·`IgnoreExtraneous`로 보호 |
| OutOfSync인데 sync 눌러도 `replicas`가 되돌아감 | `ignoreDifferences`가 diff에만 적용됨 | `RespectIgnoreDifferences=true` 추가(라이브 리소스 존재 시에만 효력) |
| sync 때 "too long" 어노테이션 오류 | `last-applied-configuration` 262144바이트 제한 초과 | `ServerSideApply=true`로 전환 |
| `OutOfSync`가 영원히 안 바뀜 | `timeout.reconciliation` 확인 필요, 웹훅 미설정, `prune: false`로 남은 extraneous | `argocd app get --refresh`/`--hard-refresh`로 즉시 확인, 웹훅·폴링 주기 점검 |
| controller CPU가 높음 | 잦은 status 변경으로 refresh 폭주 | `resource.ignoreResourceUpdates` 설정, 로그 `"Requesting app refresh caused by object update"`로 원인 kind 확인 |
| rollback이 안 됨 | auto-sync가 켜진 앱 | 문서상 rollback 불가. auto-sync를 끄거나 이전 커밋으로 revert 커밋 |
| 다른 앱 리소스를 덮어씀 | 같은 리소스를 둘 이상의 Application이 관리 | `FailOnSharedResource=true`, tracking-id 어노테이션 확인 |
| sync가 간헐적으로 실패 | 같은 SHA·파라미터에 대한 직전 sync 실패 후 자동 재시도 없음 | `retry`(limit/backoff) 설정 |

### 6.2 도입 순서 체크리스트

1. Git 저장소를 애플리케이션 소스 코드와 분리하고(공식 Best Practices의 "Separating Config Vs. Source Code Repositories") 매니페스트 리비전을 태그나 커밋 SHA로 고정합니다.
2. 애플리케이션마다 원하는 상태가 무엇인지(어떤 필드를 Argo CD가 소유하고 어떤 필드는 다른 컨트롤러가 소유하는지) 먼저 정리합니다. HPA가 관리하는 `replicas`처럼 "Git에 두지 않거나 무시할 필드"를 결정합니다.
3. `autoSync` 없이 먼저 `OutOfSync` 목록을 관찰하고, 오탐을 `ignoreDifferences`·`ServerSide Diff`·tracking 방식으로 정리합니다.
4. `autoSync`를 켜고, `prune`은 끈 채로 `selfHeal`의 동작을 확인합니다. `Sync Window`와 `Prune=confirm`·`PruneLast` 같은 안전장치를 먼저 겁니다.
5. `argocd app diff` 기반 CI 게이트, `argocd_app_info` 지표 알림, `Orphaned Resources` 모니터링을 연결해 감지 결과가 사람에게 도달하게 만듭니다.
6. `ServerSideApply`·`ServerSide Diff`로 옮길 때는 CRD와 웹훅의 동작(새 리소스 생성 시 diff 미수행, mutation 웹훅 기본 제외)을 확인하고 단계적으로 전환합니다.

### 참고 문서

- Argo CD Architectural Overview: `https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/`
- Argo CD Automated Sync Policy: `https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/`
- Argo CD Diff Strategies: `https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/`
- Argo CD Diffing Customization: `https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/`
- Argo CD Sync Options: `https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/`
- Argo CD Resource Tracking: `https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/`
- Argo CD Reconcile Optimization: `https://argo-cd.readthedocs.io/en/stable/operator-manual/reconcile/`
- Argo CD Resource Health: `https://argo-cd.readthedocs.io/en/stable/operator-manual/health/`
- Argo CD Sync Windows: `https://argo-cd.readthedocs.io/en/stable/user-guide/sync_windows/`
- Argo CD Orphaned Resources Monitoring: `https://argo-cd.readthedocs.io/en/stable/user-guide/orphaned-resources/`
- Argo CD Compare Options: `https://argo-cd.readthedocs.io/en/stable/user-guide/compare-options/`
- Argo CD Best Practices: `https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/`
- Argo CD Metrics: `https://argo-cd.readthedocs.io/en/stable/operator-manual/metrics/`
- Argo CD Notifications Triggers: `https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/triggers/`
- Argo CD FAQ: `https://argo-cd.readthedocs.io/en/stable/faq/`
- Argo CD Application Deletion: `https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/`
- argocd app diff Command Reference: `https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_diff/`
- argocd app sync / wait / get Command Reference: `https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_sync/`
- OpenGitOps GitOps Principles v1.0.0: `https://opengitops.dev/`

---

ArgoCD, GitOps, 드리프트감지, Kubernetes, OutOfSync, selfHeal, DevOps
