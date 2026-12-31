# [GitOps] Argo CD ComparisonError·SyncError 트러블슈팅: Sync 실패 로그 읽는 법

Argo CD 애플리케이션 화면에 `Unknown`과 `ComparisonError`가 뜨는데, 클러스터의 파드는 멀쩡히 돌고 있고 `git push`도 방금 했다면 어디서부터 봐야 할지 막막합니다. 반대로 어떤 앱은 `OutOfSync`인 채로 몇 시간째 그대로인데 operationState에는 실패 기록조차 없습니다.

두 증상은 이름이 비슷한 에러지만 만들어지는 위치가 다릅니다. `ComparisonError`는 Argo CD가 Git의 원하는 상태(desired state)를 만들어 라이브 상태와 비교하는 단계에서 나오고, `SyncError`는 자동 동기화(auto-sync)가 같은 리비전으로 다시 시도하지 못하는 이유를 남기는 자리입니다. 그리고 실제 배포 실패의 상세 기록은 `status.operationState`와 컴포넌트 로그에 남습니다.

본 아티클에서는 Argo CD v3.6.7 기준으로 `ComparisonError`와 `SyncError`가 각각 어느 코드 경로에서 만들어지는지, `operationState` 메시지의 `reason:` 뒤에 붙는 리소스별 오류를 어떻게 쪼개 읽는지, Sync phase·wave·hook 정보와 함께 application-controller·repo-server 로그에서 원인을 좁히는 절차를 분석합니다.

이 글의 근거는 2027-01-01에 확인한 Argo CD 공식 문서(stable, 최신 안정 릴리스 v3.6.7 기준)와 v3.6.7 태그의 소스(`controller/state.go`, `controller/appcontroller.go`, `controller/sync.go`, `gitops-engine/pkg/sync/sync_context.go`, `reposerver/repository/repository.go`, `pkg/apis/application/v1alpha1/types.go`, `cmd/argocd-repo-server/commands/argocd_repo_server.go`, `util/app/log/log.go`, `common/common.go`)입니다. 필자가 별도의 클러스터를 띄워 장애를 재현하거나 시간을 측정한 결과는 없으며, 본문의 오류 문자열과 명령은 소스와 문서에 있는 형식과 기본값을 기준으로 한 설명용 예시입니다.

---

## 1. 먼저 세 층을 구분한다: Sync Status, Conditions, OperationState

### 1.1 "상태"와 "이유"는 다른 필드에 있다

Argo CD가 Application 객체의 `status`에 적어 두는 정보는 한 덩어리가 아닙니다. 운영에서 로그를 읽기 전에 다음 세 층을 구분해야 길을 잃지 않습니다.

| 층 | 필드 | 값 | 누가 채우나 |
| --- | --- | --- | --- |
| 동기화 상태 | `status.sync.status` | `Synced`, `OutOfSync`, `Unknown` | application-controller의 `CompareAppState` |
| 조건 | `status.conditions[]` | `ComparisonError`, `SyncError` 등 9종 | 비교 단계, 검증 단계, auto-sync 단계 |
| 오퍼레이션 기록 | `status.operationState` | `phase`, `message`, `syncResult.resources[]` | sync 작업(`SyncAppState`)과 gitops-engine |

중요한 점은 **동기화 상태는 결과이고 조건은 이유**라는 것입니다. `CompareAppState`는 비교를 시작할 때 Sync Status를 `Unknown`으로 초기화하고, 목표 상태나 라이브 상태를 불러오지 못하면 `failedToLoadObjs`를 세워 마지막에 `Unknown`으로 마감합니다. 정상적으로 비교가 끝나면 리소스별 diff 결과에 따라 `Synced` 또는 `OutOfSync`가 됩니다.

`status.health.status`는 별개 축입니다. Sync Status가 `Unknown`이어도 Health는 `Healthy`로 남아 있을 수 있고, 그 반대도 가능합니다. 두 값을 함께 보면 "Git을 못 읽는 문제"인지 "읽은 매니페스트가 클러스터에 반영되지 않는 문제"인지 빨리 갈립니다.

### 1.2 Application condition 9종

조건은 `pkg/apis/application/v1alpha1/types.go`에 정의된 타입 이름을 쓰며, 접미사 규칙이 있습니다. `Error`로 끝나면 오류, `Warning`으로 끝나면 경고입니다. `IsError()` 헬퍼도 문자열 접미사만 검사합니다.

| 타입 | 종류 | 만들어지는 시점 | 전형적인 원인 |
| --- | --- | --- | --- |
| `InvalidSpecError` | Error | 매 리컨실리에 앞선 스펙·프로젝트 검증 | 필수 필드 누락, 프로젝트에서 허용하지 않는 저장소·대상, 네임스페이스 없는 네임스페이스 리소스 |
| `ComparisonError` | Error | 상태 비교 단계 | 매니페스트 생성 실패(`Failed to load target state`), 라이브 상태 로드 실패, diff 계산 실패 |
| `SyncError` | Error | 자동 동기화 단계 | 실패한 리비전으로 auto-sync가 재시도하지 않음, 전체 리소스 prune 차단, 오퍼레이션 시작 실패 |
| `UnknownError` | Error | 검증 등 기타 컨트롤러 경로 | 예상하지 못한 오류, 상태 크기가 너무 커서 저장 실패 |
| `DeletionError` | Error | Application 삭제 | 삭제 중 리소스나 finalizer 처리 실패 |
| `SharedResourceWarning` | Warning | 상태 비교 | 한 리소스를 여러 Application이 관리 |
| `RepeatedResourceWarning` | Warning | 상태 비교 | 같은 group·kind·namespace·name이 렌더링 결과에 두 번 이상 등장 |
| `ExcludedResourceWarning` | Warning | 상태 비교 | 리소스 제외 설정이나 리소스 셀렉터에 걸림 |
| `OrphanedResourceWarning` | Warning | 리소스 트리 구성 | 고아 리소스 모니터링이 관리되지 않는 리소스를 발견 |

이 글의 주제인 두 조건은 이름이 비슷하지만 **다른 단계에서, 다른 목적으로** 기록됩니다.

### 1.3 ComparisonError와 SyncError를 나란히

| 구분 | `ComparisonError` | `SyncError` |
| --- | --- | --- |
| 만드는 함수 | `appStateManager.CompareAppState` | `ApplicationController.autoSync` |
| 의미 | 원하는 상태를 만들지 못했거나, 라이브 상태와 비교하지 못했다 | 자동 동기화가 시작되지 못했거나, 같은 리비전으로 다시 시도하지 않는다 |
| Sync Status에 미치는 영향 | 보통 `Unknown` | 바꾸지 않는다. 앱은 `OutOfSync`로 남을 수 있다 |
| 수동 sync에 미치는 영향 | 수동 sync도 phase `Error`로 막는다 | 수동 sync는 막지 않는다 |
| 지워지는 시점 | 다음 비교가 성공하고 조건이 더 이상 없을 때 | 다음 auto-sync 단계가 조건 없이 끝날 때 |
| 주로 볼 곳 | condition 메시지, repo-server 로그 | condition 메시지, `status.operationState.message`, sync 정책 |

가장 흔한 착각은 `SyncError`를 "sync가 실패했다"로 읽는 것입니다. 그 실패 자체는 `status.operationState.phase`가 `Failed`로 남고, `SyncError`는 그다음 리컨실리에서 auto-sync가 같은 리비전을 다시 시도하지 않는 이유를 적어 두는 조건입니다.

### 1.4 condition은 누가 언제 지우나

조건은 한꺼번에 다시 계산되지 않습니다. `ApplicationStatus.SetConditions`는 `evaluatedTypes`로 넘긴 타입만 교체하고 나머지는 보존합니다. 같은 타입에 같은 메시지가 이미 있으면 `lastTransitionTime`을 유지하고, 메시지가 달라졌을 때만 새 시각으로 바꿉니다.

| 조건 타입 | 소유하는 단계 | 그 단계가 다시 돌 때 |
| --- | --- | --- |
| `InvalidSpecError`, `UnknownError` | 리컨실리 시작의 스펙 검증 | 오류가 남아 있으면 Sync와 Health를 `Unknown`으로 두고 그 자리에서 종료 |
| `ComparisonError`, `SharedResourceWarning`, `RepeatedResourceWarning`, `ExcludedResourceWarning` | 상태 비교 | 비교가 성공하면 조건을 지우거나 새로 계산한 값으로 교체 |
| `SyncError` | auto-sync | 다음 auto-sync가 조건 없이 끝나면 제거 |
| `OrphanedResourceWarning` | 리소스 트리 구성 | 트리 재구성 시 갱신 |

여기서 실무적으로 중요한 파생 규칙이 몇 가지 나옵니다. 검증 오류가 있으면 비교 단계 자체가 건너뛰어지므로, `ComparisonError`가 남아 있어도 스펙을 고치기 전까지는 갱신되지 않습니다. sync window가 동기화를 막고 있으면 auto-sync 단계가 건너뛰어지므로 기존 `SyncError`도 그대로 남습니다. 조건을 없애려면 원인을 고친 뒤 refresh나 다음 리컨실리를 기다려야 합니다.

---

## 2. ComparisonError: 목표 상태를 만들지 못한 경우

### 2.1 `CompareAppState`가 ComparisonError를 붙이는 지점

`controller/state.go`의 `CompareAppState`를 보면 `ComparisonError`를 추가하는 자리가 여러 곳입니다. 메시지 접두사가 원인을 거의 알려 주므로, 이 표를 외우고 있으면 condition 한 줄만 보고 1차 분류가 됩니다.

| 실패 지점 | condition 메시지의 시작 | Sync Status |
| --- | --- | --- |
| repo-server에서 매니페스트 생성 실패 | `Failed to load target state: ` | `Unknown` |
| 소스 무결성 강제 중 로컬 매니페스트 사용 | `Cannot use local manifests when source integrity is enforced` | `Unknown` |
| 로컬 매니페스트 파싱 실패 | `Failed to load local manifests: ` | `Unknown` |
| 목표 오브젝트 정규화 실패 | `Failed to normalize target state: ` | `Unknown` |
| 클러스터 라이브 상태 로드 실패 | `Failed to load live state: ` | `Unknown` |
| desired와 live 비교(diff) 계산 실패 | `Failed to compare desired state to live state: ` | `Unknown` |
| 헬스 계산 실패 | `error setting app health: ` | 비교 결과에 따름 |
| 소스 무결성 검증 실패 | 검증 오류 메시지 원문 | `Unknown` |

운영에서 90% 이상은 첫 줄인 `Failed to load target state:`입니다. 이 경로를 조금 더 들여다보면 `GetRepoObjs`가 repo-server에 `GenerateManifest` gRPC 호출을 보내다 실패했을 때, 컨트롤러가 `failed to generate manifest for source 1 of 1: `를 덧붙여 감싼 것을 볼 수 있습니다. 그래서 최종 condition 메시지는 다음처럼 세 겹으로 이어집니다.

```text
Failed to load target state: failed to generate manifest for source 1 of 1: rpc error: code = Unknown desc = ...
```

- `Failed to load target state:`는 컨트롤러가 붙입니다.
- `failed to generate manifest for source 1 of 2:`는 멀티소스에서 몇 번째 source인지 알려 줍니다.
- 그 뒤의 `rpc error: code = Unknown desc = ...`는 repo-server가 돌려준 실제 원인입니다.

### 2.2 repo-server가 돌려주는 대표 문구

repo-server는 소스 타입별로 매니페스트를 만듭니다. 소스에서 확인할 수 있는 대표적인 오류 문구는 다음과 같습니다.

| 문구 | 발생 지점 | 해석과 조치 |
| --- | --- | --- |
| `app path does not exist` | `util/app/path/path.go` | `source.path`가 없거나 브랜치·디렉터리 이름이 바뀜. 호스트 이름이 아니라 저장소 안 경로이므로 `targetRevision`과 `path`를 함께 확인 |
| `values file glob "nonexistent/*.yaml" matched no files` | Helm valueFiles 글롭 처리 | 매칭되는 파일이 없음. repo-server가 gRPC `NotFound`로 돌려주어 `rpc error: code = NotFound desc = ...` 뒤에 붙음. 파일을 채우거나 패턴을 고치거나 `ignoreMissingValueFiles`로 건너뜀 |
| `error resolving helm value files: ...` | Helm 렌더링 준비 | value 파일 경로 해석 실패 |
| `error building helm chart dependencies: ...` | Helm 의존성 처리 | `Chart.yaml`의 dependency를 받지 못함. repo-server의 의존성 저장소 접근 권한 확인 |
| `error initializing helm app object: ...` | Helm 앱 객체 초기화 | 차트 메타데이터나 렌더링 입력값 문제 |
| `Manifest generation error (cached): ...` | 매니페스트 오류 캐시 | 같은 오류가 연속으로 쌓여 캐시된 상태. 원문은 repo-server 로그에 있음 |
| `error resolving symlinks in repo root: ...` | 심링크 검사 | 저장소 밖을 가리키는 심링크이거나 권한 문제 |

여기서 `values file glob ... matched no files`는 공식 Helm 문서에 `ComparisonError` 조건의 예시로 직접 적혀 있는 문구입니다. 문서는 이 경우 Application 스펙 자체는 유효하므로 저장되고, 글롭이 파일을 하나라도 매칭하거나 패턴이 제거될 때까지 앱이 `ComparisonError`로 남는다고 설명합니다. 파일을 나중에 추가하면 스펙을 다시 수정하지 않아도 해소됩니다. 매칭이 없을 때 조용히 넘어가고 싶다면 `ignoreMissingValueFiles`를 함께 쓰면 됩니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  source:
    repoURL: https://github.com/example/helm-charts.git
    targetRevision: main
    path: charts/api
    helm:
      valueFiles:
        - values.yaml
        - envs/*.yaml
      ignoreMissingValueFiles: true
```

### 2.3 `Manifest generation error (cached)`를 읽는 법

repo-server는 매니페스트 생성이 계속 실패할 때 같은 렌더링을 무한히 반복하지 않도록 오류를 캐시합니다. `reposerver/repository/repository.go`와 `cmd/argocd-repo-server/commands/argocd_repo_server.go`를 보면 동작이 드러납니다.

- `ARGOCD_PAUSE_GEN_AFTER_FAILED_ATTEMPTS`(기본 `3`)번 연속 실패하면, 그다음 호출부터 캐시된 오류를 `Manifest generation error (cached): <원문>` 형태로 돌려줍니다.
- `ARGOCD_PAUSE_GEN_MINUTES`(기본 `60`)분이 지나면 캐시를 지우고 다시 생성을 시도합니다.
- `ARGOCD_PAUSE_GEN_REQUESTS`(기본 `0`, 비활성)를 양수로 두면 캐시된 응답을 그 횟수만큼 돌려준 뒤 재시도합니다.

공식 FAQ는 이 문구를 만났을 때 **하드 리프레시로 일시적인 문제를 넘길 수 있지만, 계속되는 원인이 있다면 하드 리프레시는 도움이 되지 않으며, repo-server 로그에서 앱 이름으로 검색해 실제 오류를 찾아야 한다**고 안내합니다. repo-server 로그는 JSON 형식이 기본이고 `application`, `appNamespace`, `cacheKey` 필드가 붙습니다. `setting manifests cache (error)`나 `manifest error cache hit: ...` 로그가 같은 앱 이름과 함께 반복되는지 확인하면 캐시 상태인지 실제 재시도 중인지 구분할 수 있습니다.

```bash
# repo-server에서 특정 앱의 매니페스트 오류만 추리기
kubectl -n argocd logs deploy/argocd-repo-server --tail=2000 \
  | jq -c 'select(.application=="guestbook") | {level,msg,time,error}'

# 캐시 히트/오류 캐시 저장 여부 확인
kubectl -n argocd logs deploy/argocd-repo-server --tail=2000 \
  | grep -E "manifest error cache|setting manifests cache"
```

여기서 `--tail`을 크게 잡고 `jq`로 필터링하는 이유는, repo-server가 여러 Application의 요청을 섞어 처리하기 때문입니다. 라인 단위 `grep`보다 JSON 필드로 앱을 좁히는 편이 빠릅니다.

### 2.4 repo 오류 유예 기간 180초

`CompareAppState`에는 repo-server 오류를 곧바로 조건으로 올리지 않고 잠시 참는 로직이 있습니다. 앱 이름별로 처음 오류를 본 시각을 `repoErrorCache`에 저장하고, `controller.repo.error.grace.period.seconds`(기본 `180`) 안에 들어오는 연속 오류는 `ErrCompareStateRepo`로 반환해 **상태를 갱신하지 않고 이전 값을 유지**합니다.

즉, Git 저장소나 매니페스트에 문제가 생겨도 대시보드는 약 3분 동안 조용합니다. 기본 폴링 주기가 120초에 최대 60초 지터라고 공식 FAQ에 적혀 있으니, 그 사이 리컨실리가 한두 번 지나가고 나서야 `Unknown`과 `ComparisonError`가 나타납니다. 장애 대응에서 "방금 전환했는데 왜 아직 이전 상태지?"라는 질문이 나온다면 이 유예 기간을 먼저 떠올려야 합니다. 대시보드는 **약 3분 동안 조용합니다**.

이 유예 기간은 두 가지 경우에 우회됩니다. 첫째, 사용자가 refresh를 요청하면 컨트롤러가 `CompareWithLatestForceResolve`로 비교해 `noRevisionCache`를 참으로 넘깁니다(`argocd app get --refresh` 또는 `--hard-refresh`). 둘째, **sync 오퍼레이션은 처음부터 `noRevisionCache=true`로 `CompareAppState`를 호출**합니다. 그래서 수동 sync는 유예 기간을 기다리지 않고 즉시 `ComparisonError`를 `operationState.message`에 적습니다.

> 유예 기간 180초와 오류 캐시 60분은 서로 다른 장치입니다. 유예 기간은 **컨트롤러가 상태 갱신을 참는 시간**이고, 오류 캐시는 **repo-server가 같은 렌더링을 다시 하지 않는 시간**입니다. 하드 리프레시는 두 장치를 모두 건너뛰는 도구입니다.

### 2.5 조건이 있으면 수동 sync도 막힌다

`controller/sync.go`의 `SyncAppState`는 적용할 매니페스트를 다시 비교한 뒤 `ComparisonError`와 `InvalidSpecError` 조건을 확인합니다. 둘 중 하나라도 있으면 오퍼레이션을 진행하지 않고 phase를 `Error`로 두며, 메시지에는 `util/argo/argo.go`의 `FormatAppConditions`가 만든 `타입: 메시지` 꼴 문자열을 `;`로 이어 붙입니다.

```text
phase: Error
message: ComparisonError: Failed to load target state: failed to generate manifest for source 1 of 1: ...
```

그래서 `argocd app sync`를 눌렀는데 곧바로 `Error`로 끝났다면, sync 자체의 문제가 아니라 매니페스트를 만들지 못한 문제일 가능성이 큽니다. 이때는 sync 재시도가 아니라 2.1~2.3의 렌더링 원인을 먼저 고쳐야 합니다.

### 2.6 InvalidSpecError와의 구분

같은 `Error` 접미사라도 `InvalidSpecError`는 비교보다 앞선 스펙 검증에서 나옵니다. `util/argo/argo.go`의 `ValidatePermissions`와 프로젝트 조회가 대표 문구를 만듭니다.

| 문구 | 원인 |
| --- | --- |
| `spec.source.repoURL and either source.path, source.chart, or source.ref are required for source ...` | 소스 필수 필드 누락 |
| `spec.source.targetRevision is required if the manifest source is a helm chart` | Helm 차트 소스에 `targetRevision` 누락 |
| `application repo <URL> is not permitted in project '<name>'` | AppProject의 `sourceRepos` 허용 목록에 없음 |
| `application destination server '<URL>' and namespace '<ns>' do not match any of the allowed destinations in project '<name>'` | 프로젝트 대상 제한 위반 |
| `Unable to get cluster: ...` | 대상 클러스터를 찾지 못함 |
| `Application referencing project <name> which does not exist` | 존재하지 않는 프로젝트 참조 |
| `Namespace for <name> <group/version/kind> is missing.` | 네임스페이스 리소스인데 `metadata.namespace`가 비어 있음 |

검증 단계에서 이런 조건이 하나라도 생기면 컨트롤러는 Sync Status와 Health Status를 모두 `Unknown`으로 바꾸고 리소스 트리를 비운 뒤 리컨실리를 종료합니다. 비교도 auto-sync도 실행되지 않으므로, 이때 화면에 다른 조건이 남아 있어도 그 값은 이전 리컨실리의 잔여물일 수 있습니다.

---

## 3. SyncError: 자동 동기화가 시작되지 못한 이유

### 3.1 SyncError가 붙는 세 경로

`controller/appcontroller.go`의 `autoSync`는 자동 동기화가 설정된 앱에 대해서만 돌고, 매 리컨실리마다 `SyncError` 조건을 새로 계산합니다. 코드에서 이 조건이 만들어지는 곳은 세 군데입니다.

| 경로 | 메시지 형식 | 조건 |
| --- | --- | --- |
| 직전 sync가 실패한 같은 리비전인데 다시 시도하지 않음 | `Failed last sync attempt to <revision>: <operationState.message>` | `alreadyAttemptedSync`가 참이고 직전 phase가 성공이 아님 |
| prune 대상만 남았는데 `allowEmpty`가 꺼져 있음 | `Skipping sync attempt to <revision>: auto-sync will wipe out all resources` | `automated.prune=true`, `automated.allowEmpty`가 거짓, 모든 리소스가 prune 대상 |
| 오퍼레이션 등록 실패 | `err.Error()` | `SetAppOperation` 호출이 실패(단, `ErrAnotherOperationInProgress`는 이미 작업 중이므로 무시) |

첫 번째가 운영에서 압도적으로 많습니다. 마지막 sync가 `Failed`로 끝나면 오퍼레이션 결과가 `status.operationState`에 남고, 컨트롤러는 같은 리비전과 같은 파라미터로 다시 sync를 걸지 않습니다. 대신 다음 리컨실리에서 `Failed last sync attempt to ...`라는 `SyncError`를 붙입니다.

```yaml
# 이런 형태의 condition이 Status에 남는다
status:
  conditions:
    - type: SyncError
      message: "Failed last sync attempt to [abc1234]: one or more objects failed to apply, reason: ..."
      lastTransitionTime: "2027-01-01T00:00:00Z"
```

### 3.2 SyncError는 "자동 재시도 중단" 표시다

`SyncError`가 떠 있는 동안에도 앱은 계속 리컨실리됩니다. 그러나 auto-sync는 같은 리비전에 대해 새 오퍼레이션을 만들지 않습니다. 해소 trigger는 다음 중 하나입니다.

- Git에 새 커밋이 올라와 리비전이 바뀜
- source·syncPolicy·syncOptions 같은 스펙이 바뀜(소스 비교가 달라짐)
- 수동으로 `argocd app sync`를 실행해 `Succeeded`가 되면, 직전 시도가 성공한 리비전과 같으므로 조건이 사라짐
- 모든 리소스가 prune 대상인 상황이라면 `automated.allowEmpty: true`를 주거나 불필요한 리소스를 Git에서 정리

> `SyncError`는 "지금 실패 중"이 아니라 "이 리비전으로는 자동으로 다시 시도하지 않는다"는 표시입니다. 원인을 고쳤다면 새 커밋을 올리거나 수동 sync를 한 번 성공시키면 조건이 사라집니다.

수동 sync는 `SyncError` 조건 때문에 막히지 않습니다. 다만 2.5에서 본 것처럼 `ComparisonError`나 `InvalidSpecError`가 있으면 phase `Error`로 끝납니다.

### 3.3 자동 sync의 재시도 정책

`autoSync`는 오퍼레이션을 만들 때 `Retry` 값을 정합니다. 앱에 `spec.syncPolicy.retry`가 없으면 코드에서 기본 한도 `5`로 채우고, 있으면 그 값을 씁니다. 공식 Automated Sync 문서는 `limit`(음수 `-1`이면 무제한), `backoff.duration`, `backoff.factor`, `backoff.maxDuration`을 설명합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    retry:
      limit: 3
      backoff:
        duration: 10s
        factor: 2
        maxDuration: 5m
    syncOptions:
      - ApplyOutOfSyncOnly=true
```

여기서 기억할 점은 **재시도 한도를 다 쓴 뒤에도 auto-sync는 같은 리비전을 다시 시도하지 않는다**는 것입니다. 재시도를 늘리면 일시적인 API 오류는 넘길 수 있지만, 매니페스트 자체가 잘못된 경우에는 횟수만 늘어날 뿐입니다.

### 3.4 sync window가 막으면 SyncError도 갱신되지 않는다

리컨실리에서 `project.Spec.SyncWindows.Matches(app).CanSync(false, nil)`가 거짓이면 `autoSync` 호출 자체를 건너뜁니다. 로그에는 `Sync prevented by sync window`가 남고, 기존 `SyncError`는 지워지지도 새로 붙지도 않은 채 그대로 유지됩니다. "sync window 시간이 끝났는데 조건이 그대로"라면 다음 리컨실리가 auto-sync 단계까지 갔는지부터 확인해야 합니다.

이미 실행 중인 오퍼레이션이 sync window에 막힌 경우에는 오퍼레이션 상태가 `Running`으로 남고 `operationState.message`에 `Sync operation blocked by sync window`가 기록되며, 종료 요청(`Terminating`)은 window와 무관하게 처리됩니다.

### 3.5 SyncError와 operationState.phase의 차이

| 관찰 | 의미 | 볼 곳 |
| --- | --- | --- |
| `OutOfSync` + `SyncError: Failed last sync attempt ...` | 직전 sync 실패, 같은 리비전 재시도 중단 | `status.operationState.message`, 실패 리소스 |
| `OutOfSync`, 조건 없음, operationState 없음 | auto-sync가 꺼져 있거나 아직 비교 전 | `spec.syncPolicy`, `argocd app get --show-operation` |
| phase `Failed` | sync는 시작했고 적용·prune·hook이 실패 | `syncResult.resources[]`의 `message` |
| phase `Error` | sync 시작 전 비교·검증·초기화에서 실패 | condition, `operationState.message` |
| phase `Succeeded` | 모든 task가 성공 | 배포는 반영됨. Health나 OutOfSync는 따로 확인 |

---

## 4. Sync 실패의 본체: OperationState와 리소스별 결과 읽기

### 4.1 operationState 구조

sync 한 번의 기록은 `status.operationState`에 남습니다. `OperationState`와 `SyncOperationResult`, `ResourceResult` 타입은 모두 `pkg/apis/application/v1alpha1/types.go`에 정의되어 있습니다.

| 필드 | 내용 |
| --- | --- |
| `phase` | `Running`, `Terminating`, `Failed`, `Error`, `Succeeded` |
| `message` | 오퍼레이션 수준의 최종 메시지(실패 원인 요약 포함) |
| `startedAt`, `finishedAt` | 시작·종료 시각 |
| `retryCount` | 재시도 횟수 |
| `operation.initiatedBy` | 자동(`automated: true`)인지 사용자인지 |
| `syncResult.revision`, `syncResult.revisions` | 실제로 적용한 커밋 SHA |
| `syncResult.resources[]` | 리소스별 결과 배열 |
| `syncResult.resources[].group`, `version`, `kind`, `namespace`, `name` | 대상 리소스 식별자 |
| `syncResult.resources[].status` | `Synced`, `SyncFailed`, `Pruned`, `PruneSkipped` |
| `syncResult.resources[].message` | 그 리소스에서 난 오류 또는 안내 |
| `syncResult.resources[].hookType`, `hookPhase` | hook이면 `PreSync`, `Sync`, `PostSync`, `SyncFail`, `Skip`와 hook의 오퍼레이션 상태 |
| `syncResult.resources[].syncPhase` | 어느 sync phase에서 처리됐는지 |
| `status.resources[].syncWave` | 비교 단계에서 계산된 리소스의 sync wave 번호 |

즉, 오퍼레이션 수준 메시지 하나만 보지 말고 `syncResult.resources[]`에서 `status`가 `SyncFailed`인 항목의 `message`를 읽어야 실제 원인이 나옵니다.

> `operationState.message`는 요약이고, 리소스별 원인은 `syncResult.resources[]`에 있습니다. `reason:` 뒤의 쉼표 목록을 리소스 단위로 나눠 읽는 것이 첫 단계입니다.

### 4.2 phase 5종

| phase | 의미 | 다음 동작 |
| --- | --- | --- |
| `Running` | task를 처리 중이거나 wave 간 대기 중 | `message`에 `waiting for ...`가 붙음 |
| `Terminating` | 종료 요청을 받고 정리 중 | 끝나면 `Failed`, 메시지 `Operation terminated` |
| `Failed` | sync가 시작됐고 리소스 적용·prune·hook이 실패 | 재시도 정책 또는 수동 조치 |
| `Error` | 비교·검증·초기화 등 sync 시작 전 문제 | 원인 고친 뒤 다시 sync |
| `Succeeded` | 모든 task 성공 | Health와 OutOfSync를 별도로 확인 |

### 4.3 operationState.message 대표 문구

`gitops-engine/pkg/sync/sync_context.go`와 `controller/sync.go`에서 확인한 대표 문구입니다. 앞의 둘은 정상 완료, 나머지는 실패·대기·차단입니다.

| 메시지 | phase | 의미 |
| --- | --- | --- |
| `successfully synced (all tasks run)` | `Succeeded` | 마지막 phase·wave까지 task를 모두 처리 |
| `successfully synced (no more tasks)` | `Succeeded` | 적용할 task가 없음(예: 매니페스트에서 모두 삭제) |
| `one or more objects failed to apply, reason: <메시지들>` | `Failed` | 리소스 적용 실패. 실패 task 메시지를 쉼표로 이어 붙임 |
| `one or more objects failed to apply (dry run)` | `Failed` | 적용 전 dry-run 검증에서 실패 |
| `one or more synchronization tasks are not valid: <메시지들>` | `Failed` | task 생성 단계에서 무효. 메시지를 정렬해 `;`로 연결 |
| `one or more synchronization tasks completed unsuccessfully, reason: <메시지들>` | `Failed` | 완료됐지만 성공하지 않은 task가 있음 |
| `one or more objects failed to apply, reason: ...` 뒤에 `\n one or more SyncFail hooks failed, reason: ...` | `Failed` | SyncFail hook도 실패한 경우 두 번째 줄이 추가됨 |
| `waiting for <reason> <group>/<kind>/<name> and N more <taskType>` | `Running` | 다음 wave·hook·prune 확인을 기다리는 중 |
| `one or more tasks are running` | `Running` | 현재 phase·wave의 task 실행 중 |
| `Operation terminated` | `Failed` | 사용자가 종료 |
| `Sync operation blocked by sync window` | `Running` | 실행 중 오퍼레이션이 sync window에 막힘 |
| `Shared resource found: <메시지>` | `Failed` | `FailOnSharedResource=true` 옵션과 공유 리소스 충돌 |
| `ComparisonError: ...;InvalidSpecError: ...` | `Error` | 비교·검증 조건 때문에 sync 거부 |
| `failed to initialize sync context: ...` | `Error` | sync 컨텍스트 초기화 실패 |

`reason:` 뒤에는 **실패한 리소스 task의 `message`가 쉼표로 이어 붙습니다**. 그래서 리소스가 여러 개 실패하면 한 줄이 길어지고, 어느 리소스의 어떤 오류인지 구분이 어려워집니다. 이때는 `syncResult.resources[]`에서 리소스별로 다시 나눠 읽는 편이 정확합니다.

### 4.4 kubectl과 jq로 읽기

CLI가 없거나 API 서버만 볼 수 있는 상황에서는 Application 객체를 직접 읽습니다.

```bash
# 1) 조건 목록을 타입과 메시지로
kubectl -n argocd get application guestbook \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.message}{"\n"}{end}'

# 2) 오퍼레이션 phase와 최종 메시지
kubectl -n argocd get application guestbook \
  -o jsonpath='{.status.operationState.phase}{"\n"}{.status.operationState.message}{"\n"}'

# 3) SyncFailed 리소스만 골라 리소스별 메시지
kubectl -n argocd get application guestbook -o json \
  | jq -r '.status.operationState.syncResult.resources[]
           | select(.status=="SyncFailed")
           | "\(.group)/\(.kind) \(.namespace)/\(.name)\t\(.message)"'

# 4) 실패한 hook과 phase 확인
kubectl -n argocd get application guestbook -o json \
  | jq -r '.status.operationState.syncResult.resources[]
           | select(.hookType != null and .hookType != "")
           | "\(.hookType)\t\(.hookPhase)\t\(.kind)/\(.name)\t\(.message // "")"'
```

`argocd` CLI는 같은 정보를 요약해서 보여 줍니다.

```bash
# 조건 표와 오퍼레이션 요약을 함께
argocd app get guestbook --show-operation

# 목록에서 조건 타입별 개수 확인
argocd app list -o wide

# JSON으로 받아 jq로 세부 확인
argocd app get guestbook -o json | jq -r '.status.conditions[] | "\(.type): \(.message)"'
```

`argocd app get`은 조건이 있으면 `CONDITION`, `MESSAGE`, `LAST TRANSITION` 세 열의 표를 출력하고, `argocd app list`는 `CONDITIONS` 열에 `SharedResourceWarning(2)`처럼 타입별 개수를 요약합니다. 조건의 `lastTransitionTime`이 오래전이라면 그 뒤로 같은 메시지가 계속 반복되고 있다는 뜻이므로, 재발 시각이 아니라 **최초 발생 시각**으로 읽어야 합니다.

---

## 5. Sync Phases·Waves·Hooks 맥락에서 로그 읽기

### 5.1 phases: 어느 단계에서 멈췄는가

공식 Sync Phases and Waves 문서는 hook 타입을 다음과 같이 정의합니다.

| Hook | 실행 시점 |
| --- | --- |
| `PreSync` | 매니페스트 적용 전 |
| `Sync` | 모든 `PreSync`가 성공한 뒤, 매니페스트 적용과 같은 시점 |
| `Skip` | 리소스 적용을 건너뜀 |
| `PostSync` | 모든 `Sync`가 성공하고 리소스가 `Healthy`가 된 뒤 |
| `SyncFail` | sync 오퍼레이션이 실패했을 때 |
| `PreDelete` | Application 삭제 전에만 실행(prune 포함 일반 sync에서는 실행되지 않음) |
| `PostDelete` | Application 리소스가 모두 삭제된 뒤(v2.10 이상) |

문서에 따르면 `PreSync` hook이 하나라도 실패하면 sync 전체가 그 자리에서 멈추고 `Failed`가 됩니다. `Sync` phase의 hook이 실패해도 전체가 실패하며 이때 `SyncFail` hook이 함께 돌고, `SyncFail` hook마저 실패하면 앞서 본 것처럼 메시지에 `one or more SyncFail hooks failed, reason: ...` 줄이 추가됩니다. hook은 선택 sync(`syncOp.Resources`가 지정된 sync)에서는 실행되지 않습니다.

### 5.2 waves: 다음 wave로 못 넘어간다

`argocd.argoproj.io/sync-wave` 어노테이션은 정수를 받고 낮은 번호부터 적용됩니다. hook과 리소스의 기본 wave는 `0`이며 음수도 쓸 수 있습니다. 문서에 따르면 wave 사이에는 다른 컨트롤러가 반응할 시간을 주기 위한 지연이 있고, 기본값은 2초이며 `ARGOCD_SYNC_WAVE_DELAY` 환경 변수로 바꿉니다.

| 규칙 | 내용 |
| --- | --- |
| 정렬 우선순위 | phase → wave(낮은 값 먼저) → kind(네임스페이스 등이 먼저, 사용자 정의 리소스가 뒤) → name |
| 시작 wave | out-of-sync이거나 unhealthy인 리소스가 있는 가장 낮은 wave |
| wave 진행 | 그 wave를 적용하고, 다시 in-sync·healthy 상태를 확인한 뒤 다음 wave로 |
| prune 순서 | 생성 순서의 역순. 높은 wave부터 지우며, 한 wave의 prune이 실패하면 더 낮은 wave는 처리하지 않고 오퍼레이션을 실패 처리 |
| 첫 wave가 unhealthy면 | 앱이 영원히 Healthy에 도달하지 못할 수 있음 |

그래서 sync가 `Running`에 오래 머물고 `message`가 `waiting for ...`를 가리키면, 실패한 리소스보다 **그 앞 wave의 어떤 리소스가 Healthy가 되지 못하는지**를 먼저 봐야 합니다. 반대로 `Failed`라면 실패한 wave까지는 앞 단계가 통과했다는 뜻이므로 실패 리소스와 그 wave를 함께 봅니다.

> `Failed`는 실패한 wave까지 앞 단계가 통과했다는 뜻이고, `Running`에 오래 머물면 실패한 리소스보다 Healthy가 되지 못한 앞 wave 리소스를 먼저 봐야 합니다.

### 5.3 `SyncFailed`와 `hookPhase`를 구분해서 읽기

리소스 결과에서 같은 실패라도 두 가지 얼굴이 있습니다.

| 관찰 | 해석 |
| --- | --- |
| `status: SyncFailed`, `hookType` 비어 있음 | 일반 리소스 적용(kubectl apply 등) 실패. `message`에 API 서버 오류 |
| `status: SyncFailed`, `hookType: PreSync` | PreSync hook 실패. 그 뒤 리소스는 적용되지 않았을 수 있음 |
| `hookType: PostSync`, `hookPhase: Running` | PostSync가 아직 끝나지 않음. Job 로그 확인 필요 |
| `status: Pruned` | prune 완료. `status.resources[]`의 `requiresPruning`과 생성 순서 역방향 wave를 함께 확인 |
| `status: PruneSkipped` | prune 대상이지만 정책·확인 절차로 건너뜀 |
| `status: SyncFailed`이면서 `status.resources[]`에 `requiresPruning: true`인 리소스 | prune 실패. 이 경우 더 낮은 wave의 prune은 진행되지 않음 |

hook Job이 실패한 경우에는 Application 객체에 원인이 다 들어 있지 않습니다. Job의 파드 로그와 이벤트를 봐야 합니다. Argo CD는 hook 정리에 `argocd.argoproj.io/hook-delete-policy`를 쓰도록 권장하고, 지정하지 않으면 `BeforeHookCreation`을 기본으로 적용합니다. `ttlSecondsAfterFinished`로 Job을 먼저 지워 버리면 Argo CD가 Job 상태를 읽지 못해 phase가 제대로 갱신되지 않을 수 있다는 주의도 문서에 있습니다.

```bash
# sync가 멈춘 hook Job 확인
kubectl -n guestbook get jobs -l app.kubernetes.io/instance=guestbook

# 실패한 hook 파드 로그
kubectl -n guestbook logs job/schema-migrate --tail=200
```

### 5.4 종료 요청과 중간 상태

sync가 오래 걸릴 때 UI의 terminate 또는 `argocd app terminate-op`를 쓰면 phase가 `Terminating`을 거쳐 `Failed`가 되고 메시지에 `Operation terminated`가 남습니다. `Terminating`은 실패가 아니라 정리 중인 상태이고, 이 상태에서도 sync window 차단이 종료 요청을 막지 않도록 코드가 처리합니다.

---

## 6. 컴포넌트별 로그와 CLI로 좁히기

### 6.1 로그가 남는 곳과 기본 형식

Argo CD의 문제는 대부분 Application 객체(`status.conditions`, `status.operationState`)와 두 컴포넌트 로그로 나눠 찾을 수 있습니다.

| 컴포넌트 | 하는 일 | 기본 로그 형식 | 앱을 찾는 필드 |
| --- | --- | --- | --- |
| `argocd-application-controller` | 비교, auto-sync, sync 오퍼레이션 실행 | JSON(`controller.log.format` 기본 `json`) | `application`, `app-namespace`, `project` |
| `argocd-repo-server` | Git 체크아웃, Helm·Kustomize·플러그인 렌더링 | JSON(`reposerver.log.format` 기본 `json`) | `application`, `appNamespace`, `cacheKey` |
| `argocd-server` | API·UI 제공 | JSON(`server.log.format` 기본 `json`) | 요청 로그 중심 |
| Redis | 매니페스트·상태 캐시 | 해당 없음 | 캐시 키 |

controller와 repo-server 모두 기본 로그 레벨이 `info`이고, 필요할 때만 `debug`로 올립니다. `controller.log.level`과 `reposerver.log.level`은 `argocd-cmd-params-cm` ConfigMap에서 바꿉니다. 로그를 오래 켜 두면 양이 많아지므로 장애 기간에만 켜는 편이 좋습니다.

```bash
# controller: 특정 앱의 최근 로그만 JSON으로
kubectl -n argocd logs statefulset/argocd-application-controller --tail=2000 \
  | jq -c 'select(.application=="guestbook") | {level,msg,time,error}'

# controller: auto-sync가 막힌 흔적
kubectl -n argocd logs statefulset/argocd-application-controller --tail=2000 \
  | jq -c 'select(.application=="guestbook") | select(.msg|test("auto-sync|auto sync|Sync prevented|failed to initiate";"i"))'

# repo-server: 렌더링 오류와 캐시 상태
kubectl -n argocd logs deploy/argocd-repo-server --tail=2000 \
  | jq -c 'select(.application=="guestbook") | {level,msg,error}'
```

controller 로그에는 `Failed to initiate auto-sync to ...`, `Skipping auto-sync: failed previous sync attempt ...`, `Skipping auto-sync: need to prune extra resources only but automated prune is disabled`, `Sync prevented by sync window` 같은 메시지가 남습니다. 이 메시지들은 `SyncError`가 붙는 경로와 정확히 대응하므로, condition만으로 애매할 때 로그로 어느 분기인지 확정할 수 있습니다.

### 6.2 repo-server 로그를 읽는 순서

repo-server는 gRPC 요청마다 로그를 남기고, 매니페스트 생성 오류 시 앱 이름과 캐시 키가 붙은 로그를 기록합니다. 순서는 다음과 같습니다.

1. `Manifest generation error (cached)`인지 확인합니다. 캐시 문구라면 실제 원문은 캐시가 만들어질 때의 로그에 있습니다.
2. `setting manifests cache (error)`와 `manifest error cache hit`가 같은 `cacheKey`로 반복되는지 봅니다.
3. `error`, `failed`, `values file glob`, `app path`, `helm`, `kustomize` 같은 키워드로 실제 렌더링 오류를 추립니다.
4. 같은 렌더링을 로컬에서 재현합니다. Helm이면 `helm template`, Kustomize이면 `kustomize build`를 같은 커밋에서 돌려 차이를 확인합니다.

```bash
# 같은 커밋을 로컬에서 렌더링해 보기
git checkout <revision>
helm template guestbook ./charts/api -f values.yaml -f envs/prod.yaml
kustomize build overlays/prod
```

### 6.3 CLI 진단 순서

| 순서 | 명령 | 무엇을 확인하나 |
| --- | --- | --- |
| 1 | `argocd app get <app> --show-operation` | 조건 표, Sync·Health, 마지막 오퍼레이션 phase와 메시지 |
| 2 | `argocd app get <app> -o json \| jq '.status.conditions'` | 조건 타입과 메시지 원문 |
| 3 | `argocd app get <app> -o json \| jq '.status.operationState.syncResult.resources[]'` | 실패한 리소스·hook과 메시지 |
| 4 | `argocd app diff <app>` | 실제로 무엇이 다른지 |
| 5 | `argocd app get <app> --hard-refresh` | 캐시와 repo 오류 유예를 우회해 즉시 다시 비교 |
| 6 | `argocd app sync <app> --dry-run` | 적용 전 검증만 수행 |
| 7 | `argocd app sync <app> --resource GROUP:KIND:NAME` | 실패한 리소스만 좁혀 재적용 |
| 8 | `argocd app logs <app>` | 파드 로그(리소스 단위) |
| 9 | `argocd repo list` | 저장소 연결 상태 확인 |
| 10 | `kubectl -n argocd logs ...` | controller·repo-server 로그 |

`argocd app sync`에는 `--retry-limit`, `--retry-backoff-duration`(기본 5초), `--retry-backoff-factor`(기본 2), `--retry-backoff-max-duration`(기본 3분), `--timeout`, `--async`, `--prune`, `--replace`, `--force`, `--server-side`, `--apply-out-of-sync-only` 같은 플래그가 있습니다. 장애 대응 중에는 `--async` 없이 결과를 기다리고, 실패 리소스는 `--resource`로 좁혀 원인을 분리하는 편이 로그가 깔끔합니다.

### 6.4 증상별로 어디를 먼저 보나

| 증상 | 첫 확인 | 다음 확인 |
| --- | --- | --- |
| `Unknown` + `ComparisonError: Failed to load target state` | condition 메시지의 repo-server 원문 | repo-server 로그, 로컬 `helm template`·`kustomize build` |
| `ComparisonError`인데 repo-server 로그가 비어 있음 | `Manifest generation error (cached)` 여부 | 이전 오류 로그, 하드 리프레시 |
| `ComparisonError: Failed to load live state` | 대상 클러스터 연결 상태 | 클러스터 시크릿, 네트워크·RBAC, controller 로그 |
| `OutOfSync` + `SyncError: Failed last sync attempt` | `operationState.message` | `syncResult.resources[]`의 `SyncFailed` 항목 |
| `OutOfSync` + 조건 없음 | `spec.syncPolicy.automated` | sync window, `argocd app get --show-operation` |
| sync가 `Error`로 즉시 종료 | condition의 `ComparisonError`·`InvalidSpecError` | 스펙 검증 문구, 프로젝트 설정 |
| sync가 `Running`에서 멈춤 | `message`의 `waiting for ...` | 앞 wave 리소스 Health, hook Job 로그 |
| sync는 `Succeeded`인데 `OutOfSync` | `argocd app diff` | `ignoreDifferences`, 정규화 차이 |

---

## 7. 실무 시나리오 다섯 가지

아래 시나리오의 메시지는 v3.6.7 소스와 문서의 문자열을 조합한 예시이며, 필자가 실제 클러스터에서 재현한 로그가 아닙니다. 운영에서 같은 문구를 만났을 때 따라갈 판단 순서로 읽어 주세요.

### 7.1 Helm values 글롭이 파일을 찾지 못한 경우

CI가 환경별 values 파일을 만들기 전에 Application이 먼저 반영되면 다음 조건이 생깁니다.

```text
ComparisonError: Failed to load target state: failed to generate manifest for source 1 of 1: rpc error: code = NotFound desc = values file glob "envs/*.yaml" matched no files
```

소스에서 이 오류는 `GlobNoMatchError`로 만들어져 gRPC `NotFound` 코드로 변환되고, 컨트롤러가 `Failed to load target state: failed to generate manifest for source 1 of 1:`를 감쌉니다. 공식 Helm 문서에는 핵심 문구인 `values file glob "nonexistent/*.yaml" matched no files`가 그대로 적혀 있습니다. 문서 설명대로 파일이 추가되면 스펙 수정 없이 다음 비교에서 해소됩니다. 파일이 영영 없을 수 있는 환경이라면 `ignoreMissingValueFiles: true`로 조건 자체를 없앱니다. 다만 이 옵션은 오타 난 패턴까지 조용히 넘기므로, 패턴을 고정한 뒤 켜는 편이 안전합니다.

### 7.2 매니페스트 렌더링 오류가 캐시된 경우

```text
ComparisonError: Failed to load target state: failed to generate manifest for source 1 of 1: rpc error: code = Unknown desc = Manifest generation error (cached): ...
```

이 메시지를 보고 하드 리프레시만 반복하면 시간을 잃습니다. FAQ가 말하듯 캐시 문구는 "같은 실패를 반복하지 않으려고 잠시 저장해 둔 오류"입니다. 먼저 repo-server 로그에서 `setting manifests cache (error)`와 그 직전의 실제 오류를 찾고, 로컬에서 `helm template`이나 `kustomize build`로 같은 실패를 재현합니다. 일시적인 저장소 네트워크 오류였다면 하드 리프레시 한 번으로 풀리지만, 차트 값이나 템플릿 오류라면 Git을 고쳐 새 커밋을 올려야 캐시 키가 바뀌면서 정상 렌더링됩니다.

### 7.3 컨테이너 env 키가 중복된 경우

공식 FAQ가 `ComparisonError`의 예로 드는 classic한 사례입니다.

```text
ComparisonError: The order in patch list: [map[name:KEY_BC value:150] map[name:KEY_BC value:500] ...] doesn't match $setElementOrder list: [...]
```

FAQ는 이 메시지에서 앞쪽 `The order in patch list:`에 중복 키가 각 값과 함께 한 번씩 나타난다고 설명합니다. 가장 흔한 자리는 컨테이너의 `env:` 목록입니다. Helm 템플릿이나 Kustomize 패치가 같은 이름의 환경 변수를 두 번 추가했는지 확인하고, 하나로 합칩니다. ApplicationSet이나 도구가 매니페스트를 자동 생성하는 경우에는 단일 파일 안에서 중복이 눈에 띄지 않을 수 있으므로, 렌더링 결과 전체에서 `env` 목록을 검사하는 편이 빠릅니다.

### 7.4 auto-sync가 조용히 멈춘 경우

화면에는 `OutOfSync`만 보이고 operationState에는 예전 실패 기록이 남아 있으며 condition에 다음이 붙어 있습니다.

```text
SyncError: Failed last sync attempt to [9f3c2a1]: one or more objects failed to apply, reason: ...
```

이 상태는 "지금 실패 중"이 아니라 "그 리비전으로는 다시 시도하지 않겠다"는 뜻입니다. 순서는 다음과 같습니다.

1. `syncResult.resources[]`에서 `status=SyncFailed`인 리소스와 메시지를 확인합니다.
2. 원인을 고쳐 새 커밋을 올리거나, 클러스터 쪽 문제라면 수정 후 `argocd app sync`를 직접 실행합니다.
3. 수동 sync가 `Succeeded`가 되면 다음 리컨실리에서 `SyncError`가 사라집니다.
4. 같은 종류의 실패가 반복된다면 `spec.syncPolicy.retry`의 한도와 backoff를 조정합니다.

### 7.5 리소스가 커서 client-side apply가 실패한 경우

공식 sync-options 문서는 client-side `kubectl apply`가 리소스 상태를 `kubectl.kubernetes.io/last-applied-configuration` 어노테이션에 저장하며, 이 어노테이션의 허용 크기가 262144바이트라는 점을 설명합니다. 큰 CRD나 큰 ConfigMap·Application 리소스는 여기서 걸려 sync가 `Failed`로 끝날 수 있습니다. 이때는 리소스나 Application에 `ServerSideApply=true`를 적용해 그 어노테이션을 쓰지 않게 합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  syncPolicy:
    syncOptions:
      - ServerSideApply=true
```

특정 리소스에만 적용하려면 해당 리소스의 어노테이션으로 좁힙니다. `Replace=true`는 `kubectl replace` 또는 `create`를 쓰는 방법이라 크기 문제를 피할 수는 있지만, 리소스를 다시 만들어야 하는 경우가 있어 삭제·재생성에 따른 위험이 있다는 경고가 문서에 있습니다. `ServerSideApply=true`가 켜져 있으면 `Replace=true`가 우선합니다.

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-options: ServerSideApply=true
```

---

## 8. 예방 설정과 체크리스트

### 8.1 운영에 자주 두는 설정

| 설정 | 기본값 | 권장·주의 |
| --- | --- | --- |
| `controller.repo.error.grace.period.seconds` | `180` | 유예 기간을 줄이면 장애가 화면에 빨리 뜨지만, 일시적인 repo-server 오류에도 `Unknown`이 자주 보임 |
| `controller.repo.server.timeout.seconds` | `60` | 큰 차트 렌더링이 오래 걸리면 timeout과 repo-server 리소스를 함께 점검 |
| `ARGOCD_PAUSE_GEN_AFTER_FAILED_ATTEMPTS` | `3` | 연속 실패 몇 번 뒤 오류 캐시로 전환할지 |
| `ARGOCD_PAUSE_GEN_MINUTES` | `60` | 캐시된 오류를 몇 분 뒤 다시 시도할지 |
| `ARGOCD_PAUSE_GEN_REQUESTS` | `0`(비활성) | 캐시 응답을 몇 번 돌려준 뒤 재시도할지 |
| `ARGOCD_SYNC_WAVE_DELAY` | `2`(초) | wave 사이 대기. 너무 짧으면 다른 컨트롤러 반응 전에 헬스를 평가 |
| `spec.syncPolicy.retry.limit` | 자동 sync는 미설정 시 `5` | 일시적 API 오류만 넘기도록 작게 두고, 실패 원인은 로그로 |
| `spec.syncPolicy.automated.prune` | 꺼짐 | 켤 때는 `allowEmpty`와 함께 검토 |
| `spec.syncPolicy.automated.selfHeal` | 꺼짐 | 수동 변경을 덮어쓰므로 긴급 조치 절차와 함께 정함 |
| 로그 레벨 | `info` | 장애 기간에만 `debug`, 끝나면 원복 |

```yaml
# argocd-cmd-params-cm 예시(필요한 항목만)
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cmd-params-cm
  namespace: argocd
data:
  controller.repo.error.grace.period.seconds: "180"
  controller.log.format: "json"
  reposerver.log.format: "json"
  # 장애 기간에만 사용
  # controller.log.level: "debug"
  # reposerver.log.level: "debug"
```

### 8.2 문제를 빨리 좁히는 9가지 점검

| 점검 항목 | 확인 방법 |
| --- | --- |
| 1. 조건의 타입과 원문 | `argocd app get <app> --show-operation` 또는 `kubectl get application -o jsonpath` |
| 2. 조건의 `lastTransitionTime` | 같은 메시지가 언제부터 이어졌는지 확인 |
| 3. `operationState.phase` | `Failed`(적용 실패)와 `Error`(시작 전 문제)를 구분 |
| 4. `SyncFailed` 리소스 | `syncResult.resources[]`에서 리소스별 `message` 분리 |
| 5. 실패한 hook | `hookType`·`hookPhase`, Job 파드 로그 |
| 6. 멈춘 wave | `message`의 `waiting for ...`, 앞 wave 리소스 Health |
| 7. repo-server 로그 | `application` 필드로 필터, `Manifest generation error (cached)` 여부 |
| 8. controller 로그 | auto-sync 분기 메시지, `Sync prevented by sync window` |
| 9. 로컬 재현 | 같은 커밋에서 `helm template`·`kustomize build` |

### 8.3 정리

`ComparisonError`와 `SyncError`는 이름만 닮았을 뿐 서로 다른 질문에 답합니다. `ComparisonError`는 "Git의 원하는 상태를 만들어 클러스터와 비교할 수 있었는가"에 대한 답이고, `SyncError`는 "자동 동기화가 왜 이 리비전을 다시 시도하지 않는가"에 대한 답입니다. 실제 배포 실패의 상세 기록은 `status.operationState`와 `syncResult.resources[]`에 있고, component 로그에서 그 앞단의 렌더링·연결 문제를 확인합니다.

장애가 났을 때는 **condition 한 줄 → `operationState`의 실패 리소스 → repo-server·controller 로그의 원문** 순서로 좁히면 됩니다. 그리고 유예 기간 180초, 오류 캐시 3회·60분, sync wave 2초 같은 기본값을 알고 있으면 "왜 아직도 이전 상태인가"에서 헤매는 시간을 줄일 수 있습니다.

> 상태가 `Unknown`이면 비교 자체가 실패한 것이고, `OutOfSync`에 `SyncError`가 붙어 있으면 비교는 됐지만 자동 동기화가 멈춘 것입니다. 두 경우 모두 sync 버튼을 연타하기 전에 condition과 operationState부터 읽어야 합니다.

---

## 참고 문서

- [Argo CD 공식 문서, FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)
- [Argo CD 공식 문서, Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD 공식 문서, Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Argo CD 공식 문서, Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Argo CD 공식 문서, Compare Options](https://argo-cd.readthedocs.io/en/stable/user-guide/compare-options/)
- [Argo CD 공식 문서, Sync Applications with Kubectl](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-kubectl/)
- [Argo CD 공식 문서, Helm (valueFiles 글롭과 ignoreMissingValueFiles)](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
- [Argo CD 공식 문서, Troubleshooting Tools](https://argo-cd.readthedocs.io/en/stable/operator-manual/troubleshooting/)
- [Argo CD 공식 문서, argocd-cmd-params-cm.yaml](https://argo-cd.readthedocs.io/en/stable/operator-manual/argocd-cmd-params-cm-yaml/)
- [Argo CD 공식 문서, High Availability](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [argocd app get 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_get/)
- [argocd app sync 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_sync/)
- [argocd app diff 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_diff/)
- [argocd app rollback 명령 문서](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_rollback/)
- [Argo CD v3.6.7 릴리스](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7)
- [Argo CD v3.6.7 소스, controller/state.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/state.go)
- [Argo CD v3.6.7 소스, controller/appcontroller.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/appcontroller.go)
- [Argo CD v3.6.7 소스, controller/sync.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/controller/sync.go)
- [Argo CD v3.6.7 소스, gitops-engine sync_context.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/gitops-engine/pkg/sync/sync_context.go)
- [Argo CD v3.6.7 소스, reposerver/repository/repository.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/reposerver/repository/repository.go)
- [Argo CD v3.6.7 소스, Application 타입 정의](https://github.com/argoproj/argo-cd/blob/v3.6.7/pkg/apis/application/v1alpha1/types.go)
- [Argo CD v3.6.7 소스, argocd-repo-server 명령(오류 캐시 환경 변수)](https://github.com/argoproj/argo-cd/blob/v3.6.7/cmd/argocd-repo-server/commands/argocd_repo_server.go)
- [Argo CD v3.6.7 소스, 앱 로그 필드](https://github.com/argoproj/argo-cd/blob/v3.6.7/util/app/log/log.go)
- [Argo CD v3.6.7 소스, util/argo/argo.go(조건 문자열 형식)](https://github.com/argoproj/argo-cd/blob/v3.6.7/util/argo/argo.go)
- [Kubernetes 문서, Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [티스토리, DevOps 심화 Argo CD와 GitOps 드리프트 감지](https://find-marshmello.tistory.com/307)
- [티스토리, K8s 심화 파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)
