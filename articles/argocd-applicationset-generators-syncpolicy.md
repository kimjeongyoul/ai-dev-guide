# [GitOps] Argo CD ApplicationSet: generators로 멀티 클러스터 Application 자동 생성과 syncPolicy 주의점

클러스터가 3개에서 30개로 늘어나면 Argo CD Application 매니페스트는 이름만 조금 다른 YAML 30개가 됩니다. 새 클러스터를 등록할 때마다 파일을 복사하고, 이미지 태그를 올릴 때마다 30개 파일을 같은 값으로 고치고, 하나를 빠뜨리면 그 클러스터만 조용히 이전 버전에 머뭅니다. 애플리케이션 목록도 Git에 있는데 그것을 바라보는 Application 목록은 또 따로 Git에 있어야 하는 이중 관리가 시작됩니다.

ApplicationSet은 이 반복을 generator와 template로 바꾸는 Kubernetes 컨트롤러입니다. 문제는 `syncPolicy`라는 같은 이름의 필드가 ApplicationSet과 생성된 Application 양쪽에 존재하고, `preserveResourcesOnDeletion`이나 `applicationsSync` 같은 옵션이 평소에 기대하는 동작과 반대로 움직이는 경우가 많다는 점입니다. GitHub generator가 Git에 푸시한 즉시 반영될 것이라 믿었는데 3분 넘게 기다리게 되는 이유도, ApplicationSet을 지웠는데 클러스터 리소스가 함께 사라지는 이유도 문서의 기본값과 렌더링 순서에서 나옵니다.

본 아티클에서는 ApplicationSet 컨트롤러가 generator에서 파라미터를 만들고 template로 Application을 렌더링하는 전체 경로, 열 가지 generator의 파라미터와 조회 주기, Go Template과 templatePatch의 제약, 그리고 `spec.syncPolicy`의 두 갈래(applicationsSync, preserveResourcesOnDeletion)와 template의 `syncPolicy.automated`가 섞일 때 생기는 사고를 소스 코드 기준으로 분석합니다. 마지막으로 status 조건과 오류 메시지로 Application이 생성되지 않는 원인을 추적하는 절차와 운영 체크리스트를 정리합니다.

이 글의 근거는 2027-01-02에 확인한 Argo CD 공식 문서(문서 `stable`, 2026-12-15 공개된 최신 릴리스 v3.6.7 기준 v3.6 계열)와 v3.6.7 태그 소스(`applicationset/controllers/applicationset_controller.go`, `applicationset/controllers/template/template.go`, `applicationset/utils/createOrUpdate.go`, `applicationset/utils/utils.go`, `applicationset/utils/policy.go`, `applicationset/generators/*.go`, `pkg/apis/application/v1alpha1/applicationset_types.go`, `cmd/argocd-applicationset-controller/commands/applicationset_controller.go`, `manifests/crds/applicationset-crd.yaml`)입니다. 필자가 별도 클러스터를 띄워 Application을 대량 생성하거나 시간을 측정한 실험 결과는 없으며, 본문의 주기와 정책 값은 모두 문서와 소스에 적힌 기본값입니다. YAML과 명령은 공식 문서에 정의된 필드와 플래그를 기준으로 한 설명용 예시입니다.

---

## 1. ApplicationSet이 푸는 문제: Application을 손으로 복제하지 않기

### 1.1 Application 30개를 복사하던 방식이 무너지는 지점

멀티 클러스터 배포를 Application YAML 복사로 하면 세 가지 지점에서 반드시 어긋납니다. 첫째는 신규 클러스터 등록입니다. 클러스터 Secret을 Argo CD에 추가해도 Application은 사람이 만들어 주어야 하므로, 클러스터 등록과 배포 등록이 서로 다른 작업이 됩니다. 둘째는 공통 변경입니다. `targetRevision`을 올리거나 Helm value 한 줄을 바꿀 때 30개 파일을 같은 내용으로 고쳐야 하고, 이 과정에서 하나가 빠지면 드리프트가 Git 안에서 생깁니다. 셋째는 임시 환경과 PR 미리보기처럼 수명이 짧은 Application입니다. Pull Request마다 Application을 만들고 닫힐 때 지우는 일을 사람이 반복하기 어렵습니다.

이때 흔히 쓰는 app-of-apps 패턴은 Application YAML을 담은 디렉터리를 다른 Application이 바라보게 하는 방식입니다. 이 패턴도 GitOps의 원칙에는 맞지만, 결국 클러스터마다 Application YAML을 생성하는 템플릿 도구(Helm, Kustomize, Jsonnet 등)를 따로 두어야 합니다. ApplicationSet은 그 템플릿 도구를 Kubernetes CRD와 컨트롤러로 품고 있는 구조라고 보면 됩니다. Argo CD v2.3부터 ApplicationSet 컨트롤러는 Argo CD 설치에 함께 번들됩니다.

### 1.2 ApplicationSet 컨트롤러의 책임 범위

공식 문서의 설명 중 가장 중요한 문장은 "ApplicationSet 컨트롤러의 유일한 책임은 Argo CD 네임스페이스 안에서 Application 리소스를 생성, 수정, 삭제하는 것"이라는 부분입니다. 정리하면 다음과 같습니다.

- ApplicationSet 컨트롤러는 Application 커스텀 리소스만 만듭니다. Deployment, Service, ConfigMap 같은 클러스터 리소스는 만들지 않습니다.
- Argo CD가 설치된 클러스터 외에 다른 클러스터로 직접 연결하지 않습니다. 대상 클러스터에 실제로 배포되는 것은 Argo CD application controller의 몫입니다.
- 기본 설정에서는 컨트롤러가 설치된 네임스페이스(보통 `argocd`) 안의 ApplicationSet만 봅니다. AppSet in any namespace 기능을 켜야 다른 네임스페이스를 다룰 수 있습니다.
- 생성된 Application은 ApplicationSet과 같은 네임스페이스에 만들어집니다. 소스 코드에서도 렌더링 직후 `app.Namespace = applicationSetInfo.Namespace`로 고정합니다.

| 구분 | ApplicationSet 컨트롤러 | Argo CD application controller |
| --- | --- | --- |
| 읽는 것 | ApplicationSet, 클러스터 Secret, (Git/OCI generator면) repo-server의 파일 목록 | Application, Git 저장소 매니페스트, 대상 클러스터 라이브 상태 |
| 쓰는 것 | Application 커스텀 리소스 생성/수정/삭제, ApplicationSet status | 대상 클러스터의 Deployment, Service, ConfigMap 등 |
| 주기 | generator별 requeue, 이벤트 감시 | 기본 120초 + 최대 60초 지터의 reconciliation |
| 실패했을 때 보이는 곳 | ApplicationSet `status.conditions`의 `ErrorOccurred` | Application `status.conditions`의 `SyncError`, `ComparisonError` |

두 번째 표의 마지막 줄은 트러블슈팅에서 자주 헷갈리는 지점입니다. Application이 아예 안 생겼다면 ApplicationSet 컨트롤러의 문제이고, Application은 생겼는데 클러스터와 어긋난다면 Argo CD application controller의 문제입니다. GitOps 드리프트 감지와 비교 전략은 [DevOps 심화, Argo CD와 GitOps 드리프트 감지](https://find-marshmello.tistory.com/307)에서, `ComparisonError`와 `SyncError`를 읽는 법은 [GitOps, Argo CD ComparisonError·SyncError 트러블슈팅](https://find-marshmello.tistory.com/316)에서 다룹니다.

### 1.3 최소 예제로 전체 흐름 보기

공식 문서의 예제를 그대로 옮겨 보겠습니다. `goTemplate: true`와 `goTemplateOptions: ["missingkey=error"]`를 함께 두는 것이 v3.x에서 권장되는 형태입니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - list:
      elements:
      - cluster: engineering-dev
        url: https://1.2.3.4
      - cluster: engineering-prod
        url: https://2.4.6.8
  template:
    metadata:
      name: '{{.cluster}}-guestbook'
    spec:
      project: my-project
      source:
        repoURL: https://github.com/infra-team/cluster-deployments.git
        targetRevision: HEAD
        path: guestbook/{{.cluster}}
      destination:
        server: '{{.url}}'
        namespace: guestbook
```

이 ApplicationSet 하나에서 Application 두 개(`engineering-dev-guestbook`, `engineering-prod-guestbook`)가 만들어집니다. 컨트롤러의 reconcile 루틴은 소스 기준으로 다음 순서로 동작합니다.

1. ApplicationSet을 읽습니다. `metadata.deletionTimestamp`가 있으면 삭제 처리만 하고 끝냅니다.
2. 각 generator로 파라미터 집합을 만들고, 파라미터 집합마다 template을 렌더링해 Application 목록(desired)을 만듭니다(`template.GenerateApplications`). 이 단계에서 실패하면 `ErrorOccurred` 조건을 `ApplicationGenerationFromParamsError` 또는 `RenderTemplateParamsError` 사유로 기록하고 3분 뒤 다시 시도합니다.
3. 만들어진 Application 목록을 검증합니다(`validateGeneratedApplications`). 이름이 비어 있거나, 이름이 중복되거나, `project`가 존재하지 않거나, `destination` 클러스터를 찾지 못하면 그 Application은 무효로 표시합니다.
4. 같은 컨트롤러 소유(ownerReference의 controller가 이 ApplicationSet)인 기존 Application을 이름으로 조회합니다.
5. 정책이 허용하면 유효한 Application을 생성/수정하고, desired 목록에 더 이상 없는 기존 Application을 삭제합니다.
6. `status.resources`와 `status.conditions`를 갱신하고, generator가 요청한 requeue 시간(가장 짧은 값)을 반환합니다.

2번과 3번의 순서가 중요합니다. generator가 에러를 내면 정책과 관계없이 아무 Application도 만들지 못하고, 검증 에러는 그 Application만 건너뛰고 나머지 유효한 Application은 그대로 생성됩니다. 이 차이는 5장의 오류 메시지 표에서 다시 정리합니다.

> Application이 아예 보이지 않으면 ApplicationSet 컨트롤러의 `status.conditions`를 보고, Application은 보이는데 동기화가 안 되면 Argo CD application controller의 `status.conditions`를 봅니다. 두 컨트롤러의 실패 지점이 다릅니다.

---

## 2. generators 지형: 무엇을 기준으로 파라미터를 만드는가

### 2.1 열 가지 generator 한눈에 보기

generator는 template에 채워 넣을 파라미터(key-value)를 만드는 역할입니다. v3.6.7 문서는 열 가지 generator를 소개합니다. 데이터 원천과 기본 재조회 주기를 함께 정리했습니다.

| generator | 데이터 원천 | 대표 파라미터 | 기본 재조회 | 주의할 점 |
| --- | --- | --- | --- | --- |
| List | ApplicationSet에 직접 적은 리터럴 목록 | 임의 키 값(v0.2.0부터 `cluster`/`url` 강제 아님) | 없음 | 대상 클러스터는 Argo CD에 미리 등록되어 있어야 함 |
| Cluster | Argo CD 클러스터 Secret | `name`, `nameNormalized`, `server`, `project`, `metadata.labels.*`, `metadata.annotations.*` | 없음(Secret 이벤트로 재큐) | in-cluster는 Secret이 없어 selector에서 빠짐 |
| Git | Git 저장소의 디렉터리 또는 파일 | `path.path`, `path.basename`, `path.filename`, 파일 키 값 | 3분 | repo-server 경유, revision 캐시 영향 |
| OCI | OCI 아티팩트의 디렉터리 또는 파일 | `path.*`, 파일 키 값 | 3분 | 서명 검증 미지원 |
| Matrix | 자식 generator 두 개의 조합 | 두 자식 파라미터의 합집합 | 자식 중 최소값 | 정확히 두 개, 1단계 중첩만 |
| Merge | 기본 generator와 덮어쓰기 generator들 | `mergeKeys` 기준으로 병합 | 자식 중 최소값 | 병합된 결과 세트는 기본 generator 기준 |
| SCM Provider | GitHub, GitLab 등 조직의 저장소 목록 | `repository`, `organization`, `url`, `branch`, `sha`, `labels` | 30분 | `tokenRef` Secret 노출 주의 |
| Pull Request | 저장소의 열린 PR/MR 목록 | `number`, `branch`, `branch_slug`, `head_sha`, `author` | 30분 | PR이 닫히면 Application이 삭제됨 |
| Cluster Decision Resource | 외부 컨트롤러가 만든 결정 목록(duck typing) | `name`, `server`, 결정 목록의 임의 키 | 3분 | 클러스터는 Argo CD에 등록되어 있어야 함 |
| Plugin | HTTP RPC 플러그인 응답 | 플러그인이 정한 임의 키 | 30분 | 토큰 인증, 대상 URL 통제 필요 |

기본 재조회 주기는 소스 기준입니다. Git, OCI, Cluster Decision Resource는 `DefaultRequeueAfter` 3분(환경 변수 `ARGOCD_APPLICATIONSET_CONTROLLER_REQUEUE_AFTER`로 변경 가능), Pull Request, SCM Provider, Plugin은 각각 30분입니다. List와 Cluster는 requeue 타이머를 두지 않습니다. 이 차이는 5.3절에서 자세히 다룹니다.

### 2.2 List와 Cluster: Argo CD가 아는 것만 대상으로

List generator는 가장 단순합니다. `elements` 아래 임의의 문자열 키-값 쌍을 나열하면 그 개수만큼 Application이 만들어집니다. v0.1.0에서는 `cluster`와 `url` 키가 필수였지만 v0.2.0부터 임의 키를 쓸 수 있고, `values` 하위에 값을 넣을 수도 있습니다. List generator는 클러스터를 만들어 주지 않습니다. 여기 적은 `url`이나 이름은 Argo CD에 이미 등록된 클러스터여야 합니다.

Cluster generator는 Argo CD가 관리하는 클러스터 Secret을 읽어 파라미터로 바꿉니다. 제공되는 파라미터는 다음과 같습니다.

- `name`: 클러스터 이름
- `nameNormalized`: Kubernetes 리소스 이름에 쓸 수 있게 소문자 영숫자, `-`, `.`만 남긴 이름
- `server`: 클러스터 API 서버 URL
- `project`: Secret에 `project` 필드가 있으면 그 값, 없으면 빈 문자열
- `metadata.labels.<key>`, `metadata.annotations.<key>`: 클러스터 Secret의 라벨과 어노테이션

여기서 자주 밟는 함정이 어노테이션입니다. 문서는 `argocd.argoproj.io/refresh`, `argocd.argoproj.io/refresh-timestamp`, `argocd.argoproj.io/hydrate`, `argocd.argoproj.io/hydrate-timestamp`, `argocd.argoproj.io/tracking-id`, `argocd.argoproj.io/installation-id`, `kubectl.kubernetes.io/last-applied-configuration` 같은 Argo CD나 kubectl이 스스로 쓰는 어노테이션은 클러스터 generator 파라미터로 노출하지 않는다고 명시합니다. 예를 들어 `argocd.argoproj.io/refresh`에는 클러스터 캐시를 무효화할 때마다 타임스탬프가 찍히는데, 이것이 파라미터로 새어 나가 template에 들어가면 refresh가 refresh를 부르는 루프가 생기기 때문입니다.

클러스터를 라벨로 고르는 selector와 추가 값을 넘기는 `values` 필드도 알아 두어야 합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - clusters:
      selector:
        matchLabels:
          type: 'staging'
      values:
        revision: HEAD
  - clusters:
      selector:
        matchLabels:
          type: 'production'
      values:
        revision: stable
  template:
    metadata:
      name: '{{.name}}-guestbook'
    spec:
      project: "my-project"
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps/
        targetRevision: '{{.values.revision}}'
        path: guestbook
      destination:
        server: '{{.server}}'
        namespace: guestbook
```

Cluster generator를 쓸 때 자주 걸리는 부분은 다음 네 가지입니다.

- **`values`의 값은 `values.` 접두사가 붙습니다.** 위 예에서 `revision`은 `{{.revision}}`이 아니라 `{{.values.revision}}`로 참조합니다. 문서도 이 접두사를 빠뜨리지 말라고 강조합니다.
- **in-cluster 클러스터는 selector에 걸리지 않습니다.** Argo CD를 설치한 클러스터 자신은 기본적으로 Secret이 없어서 `metadata.labels`가 비어 있습니다. 로컬 클러스터를 빼려면 `argocd.argoproj.io/secret-type: cluster` 라벨을 selector에 넣으면 되고, 반대로 로컬 클러스터도 라벨로 고르고 싶으면 Web UI에서 `in-cluster` 이름을 바꿔 셀프 Secret을 만들게 해야 합니다.
- **밑줄이 들어간 클러스터 이름은 Application 이름을 깨뜨립니다.** `my_cluster`라는 클러스터 이름을 그대로 `metadata.name`에 넣으면 Kubernetes 이름 규칙에 어긋납니다. `nameNormalized`를 쓰면 `my-cluster`로 바뀝니다.
- **`values` 안에서 다른 파라미터를 보간할 수 있습니다.** `values: { revision: '{{index .metadata.annotations "my-custom-annotation"}}' }`처럼 클러스터 Secret의 값으로 `values`를 채울 수 있습니다.
- **`flatList: true`는 Application을 하나만 만듭니다.** 모든 클러스터 정보를 하나의 목록으로 모아 Helm value 등에 넣고 싶을 때 씁니다.
- **Kubernetes 버전으로 클러스터를 고를 수 있습니다.** 클러스터 Secret에 `argocd.argoproj.io/auto-label-cluster-info: "true"` 라벨이 있으면 컨트롤러가 `argocd.argoproj.io/kubernetes-version` 라벨을 동적으로 붙입니다.

### 2.3 Git과 OCI: 저장소 구조가 곧 배포 목록

Git generator는 하위 유형이 둘입니다. `directories`는 저장소의 디렉터리 구조로 파라미터를 만들고, `files`는 지정한 패턴에 맞는 JSON/YAML 파일 내용을 파라미터로 만듭니다.

디렉터리 generator 예시는 다음과 같습니다. `goTemplate: true`에서는 경로 파라미터가 문자열이 아니라 객체가 되었으므로 `{{.path.path}}`와 `{{.path.basename}}`을 씁니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cluster-addons
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - git:
      repoURL: https://github.com/argoproj/argo-cd.git
      revision: HEAD
      directories:
      - path: applicationset/examples/git-generator-directory/cluster-addons/*
  template:
    metadata:
      name: '{{.path.basename}}'
    spec:
      project: "my-project"
      source:
        repoURL: https://github.com/argoproj/argo-cd.git
        targetRevision: HEAD
        path: '{{.path.path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{.path.basename}}'
      syncPolicy:
        syncOptions:
        - CreateNamespace=true
```

Git generator가 제공하는 경로 파라미터는 표로 정리할 수 있습니다.

| 파라미터 | 의미 |
| --- | --- |
| `.path.path` | 패턴에 일치한 디렉터리 경로(파일 generator면 파일이 들어 있는 디렉터리) |
| `index .path.segments n` | 경로를 요소로 나눈 배열의 n번째 값 |
| `.path.basename` | 경로의 가장 오른쪽 디렉터리 이름 |
| `.path.basenameNormalized` | `.path.basename`에서 맞지 않는 문자를 `-`로 바꾼 값 |
| `.path.filename` | 일치한 파일 이름(파일 generator) |
| `.path.filenameNormalized` | 파일 이름에서 맞지 않는 문자를 `-`로 바꾼 값 |

경로 관련 파라미터를 둘 이상의 Git generator가 동시에 만들면 키가 충돌하므로, Matrix 안에서 Git generator를 두 개 쓸 때는 `pathParamPrefix`를 지정해 `app.path.path`처럼 접두사를 붙여야 합니다.

디렉터리와 파일 모두에서 주의할 점이 있습니다.

- **`exclude`가 `include`보다 우선합니다.** `path: /d/*`를 포함하고 `/d/f`만 빼고 싶다면 `exclude: true` 규칙이 하나라도 걸리는 순간 빠지므로, 먼저 넓게 포함한 뒤 뺄 경로를 나열하거나 `path.Match` 문법(`/d/[fg]`)으로 뺍니다. `.git`처럼 점으로 시작하는 디렉터리는 자동으로 제외됩니다.
- **파일 generator의 glob은 기본적으로 탐욕적입니다.** `cluster-charts/*/*/values.yaml`이라고 써도 기존 구현은 `**`처럼 하위 디렉터리까지 훑습니다. 이 동작을 바꾸는 `--enable-new-git-file-globbing` 플래그(`applicationsetcontroller.enable.new.git.file.globbing`, 기본 `false`)가 따로 있고, 문서는 기본값이 나중에 바뀔 수 있다고 적습니다.
- **Git generator는 repo-server를 거칩니다.** 그래서 repo-server의 revision 캐시 만료(`timeout.reconciliation`)가 Git generator의 3분 폴링보다 길면, 새 커밋의 파일이 캐시가 만료될 때까지 보이지 않을 수 있습니다. 문서가 직접 경고하는 부분입니다.
- **`requeueAfterSeconds`로 폴링 주기를 바꿉니다.** ApplicationSet마다 또는 generator마다 지정할 수 있고, 기본값은 3분입니다.
- **즉시 새로고침은 어노테이션과 웹훅으로 합니다.** ApplicationSet에 `argocd.argoproj.io/application-set-refresh` 어노테이션을 붙이면 Git 참조를 revision 캐시를 건너뛰고 직접 해석하며, 컨트롤러는 reconcile 후 그 어노테이션을 지웁니다. 웹훅은 API 서버 웹훅이 아니라 ApplicationSet 컨트롤러가 따로 띄우는 `/api/webhook` 서버(ClusterIP 서비스, 필요하면 별도 Ingress)로 받습니다. GitHub 웹훅은 Content type을 `application/json`으로 보내야 하고, 공유 시크릿은 `argocd-secret`의 `webhook.github.secret`에 넣습니다. 문서는 시크릿 없이도 웹훅 페이로드를 신뢰하지 않고 새로고침에만 쓰므로 안전하다고 설명하지만, 공개 노출 시에는 시크릿을 두라고 권합니다.

파일 generator는 JSON/YAML 파일 내용을 평탄화해 파라미터로 만듭니다. 아래처럼 `config.json`의 `cluster.name`, `cluster.address`가 그대로 파라미터가 됩니다.

```json
{
  "cluster": {
    "owner": "cluster-admin@company.com",
    "name": "engineering-dev",
    "address": "https://1.2.3.4"
  }
}
```

```yaml
  generators:
  - git:
      repoURL: https://github.com/argoproj/argo-cd.git
      revision: HEAD
      files:
      - path: "applicationset/examples/git-generator-files-discovery/cluster-config/**/config.json"
  template:
    metadata:
      name: '{{.cluster.name}}-guestbook'
```

OCI generator는 Git generator와 같은 하위 유형(`directories`, `files`)을 OCI 아티팩트에 적용합니다. 미리 렌더링한 매니페스트를 `oras push` 같은 도구로 버전 태그와 함께 올려 두고, `repoURL: oci://ghcr.io/my-org/platform`, `revision: v1.2.3`처럼 참조합니다. 인증은 일반 OCI 기반 Argo CD Application과 같은 저장소 자격 증명(`enableOCI: true`)을 쓰고, GHCR의 `package` 이벤트 웹훅을 받으면 `repoURL`과 `revision`(태그 또는 semver 제약)이 일치하는 ApplicationSet이 새로고침됩니다. 다만 cosign 같은 아티팩트 서명 검증은 아직 지원하지 않아 `AppProject.spec.sourceIntegrity` 적용 대상이 아닙니다.
### 2.4 SCM Provider, Pull Request, Cluster Decision Resource, Plugin

이 네 개는 외부 시스템의 상태를 읽어 파라미터로 바꾼다는 공통점이 있습니다. 외부 호출이 들어가는 만큼 재조회 기본값이 30분이거나, 토큰과 네트워크 경로를 다루는 설정이 따로 있습니다.

**SCM Provider generator**는 GitHub 조직, GitLab 그룹 같은 범위에서 저장소 목록을 훑습니다. 저장소 하나가 배포 단위인 마이크로서비스 구성에 맞습니다. GitHub 기준으로 `organization`, 선택적 `tokenRef`(Secret 이름과 키) 또는 `appSecretName`(GitHub App repo-creds 형식 Secret), `allBranches`, `excludeArchivedRepos`를 받습니다. `allBranches: true`면 저장소의 모든 브랜치가 후보가 되므로 보통 `branchMatch` 필터와 같이 씁니다. 필터는 `repositoryMatch`, `pathsExist`, `pathsDoNotExist`, `labelMatch`, `branchMatch`이고, 필터 안의 조건은 모두 참이어야 하며 필터가 여러 개면 그중 하나만 맞아도 포함됩니다. GitHub과 GitLab은 저장소 topic을 라벨로 쓸 수 있습니다. 템플릿 파라미터는 `organization`, `repository`, `repository_id`, `url`, `branch`, `branchNormalized`, `sha`, `short_sha`, `short_sha_7`, `labels`입니다.

**Pull Request generator**는 저장소의 열린 PR(MR)을 찾아 PR마다 Application을 만듭니다. GitHub은 `owner`, `repo`, 선택적 `api`(GitHub Enterprise), `tokenRef`, `appSecretName`, `labels`를 받고, GitLab은 `project`, `api`, `tokenRef`, `labels`, `pullRequestState`, `insecure`, `caRef`를 받습니다. Bitbucket Server, Bitbucket Cloud, Gitea, Azure DevOps도 각각 절이 있습니다. 필터로는 `branchMatch`, `targetBranchMatch`, `titleMatch`가 있고, GitHub과 GitLab은 `labels` 필터도 지원합니다. PR이 열려 있을 때 생성된 Application은 PR이 닫히거나 조건에서 벗어나면 ApplicationSet 컨트롤러가 삭제합니다. 이 동작은 `preserveResourcesOnDeletion`이나 삭제 정책과 상호작용하므로 4장에서 다시 봅니다.

PR generator의 파라미터 중 이름을 만들 때 유용한 것은 `branch_slug`, `target_branch_slug`입니다. 문서에 따르면 이 값은 RFC 1123 DNS 라벨 규칙에 맞게 정리되고 50자에서 잘립니다. 브랜치 이름을 `metadata.name`에 그대로 넣으면 대문자나 `/` 때문에 Kubernetes가 거부하므로 slug를 쓰는 편이 안전합니다. 그 밖에 `number`, `title`, `branch`, `target_branch`, `head_sha`, `head_short_sha`, `head_short_sha_7`, `author`, `labels`(Go Template일 때만)가 있습니다.

**Cluster Decision Resource generator**는 Argo CD가 직접 클러스터를 고르는 대신, 외부 컨트롤러가 결정한 목록을 duck typing으로 읽습니다. 예를 들어 Open Cluster Management의 `PlacementDecision`처럼 "지금 이 애플리케이션을 배치할 클러스터 몇 개"를 다른 컨트롤러가 정하는 구조입니다. `configMapRef`로 대상 리소스의 `apiVersion`, `kind`, `statusListKey`, `matchKey`를 알려 주는 ConfigMap을 가리키고, `name` 또는 `labelSelector`로 리소스를 고릅니다. 결정 목록에 적힌 클러스터 이름은 Argo CD에 이미 등록되어 있어야 합니다. ConfigMap은 ApplicationSet과 같은 네임스페이스(보통 `argocd`)에 두어야 합니다.

**Plugin generator**는 컨트롤러가 HTTP POST로 사용자 플러그인을 호출해 파라미터를 받아옵니다. `configMapRef.name`으로 플러그인 설정 ConfigMap을 가리키고, 그 ConfigMap의 `baseUrl`, `token`, `requestTimeout`(기본 30초)을 읽습니다. 토큰은 `argocd-secret`이나 `app.kubernetes.io/part-of: argocd` 라벨이 붙은 다른 Secret에 넣고 ConfigMap에는 `$plugin.myplugin.token` 또는 `$secret-name:key` 형태로 참조만 적습니다. 플러그인은 `/api/v1/getparams.execute` 경로에서 요청 본문의 `input.parameters`를 읽고 `output.parameters` 배열을 돌려주어야 합니다. 응답에서 `generator.input.parameters`와 `values`는 예약된 키라서 플러그인이 같은 이름을 넣어도 ApplicationSet 스펙의 값으로 덮어써집니다. 플러그인을 Matrix의 두 번째 자식으로 두면 첫 번째 generator가 만든 파라미터(예: PR 브랜치)를 `input.parameters`로 넘겨 브랜치별 이미지 다이제스트를 받아오는 식의 조합이 가능합니다.

### 2.5 Matrix와 Merge: 조합과 덮어쓰기

**Matrix generator**는 자식 generator 두 개의 파라미터를 모든 조합(직교곱)으로 펼칩니다. 예를 들어 Git 디렉터리 generator가 앱 2개를, Cluster generator가 클러스터 2개를 만들면 Application은 2 x 2 = 4개가 됩니다.

Matrix에서 자주 틀리는 구조 규칙은 다음과 같습니다. 문서의 제한 사항과 소스의 오류 메시지가 일치합니다.

- 자식 generator는 정확히 두 개여야 합니다. 하나면 `found less than two generators, Matrix support only two`, 셋 이상이면 `found more than two generators, Matrix support only two`입니다.
- 배열 한 항목에 generator를 두 개 넣으면 Kubernetes 스키마 검증은 통과하지만 컨트롤러가 `found more than one generator in matrix.Generators`로 실패합니다.
- Matrix나 Merge는 한 번만 중첩할 수 있습니다. Matrix 안에 Matrix를 다시 넣는 세 번째 단계는 지원하지 않습니다.
- 자식 generator에 붙인 `template` 오버라이드는 처리되지 않습니다.
- 첫 번째 자식의 파라미터를 두 번째 자식 안에서 보간할 수 있지만, 소비하는 자식이 생산하는 자식보다 뒤에 와야 합니다. 두 자식이 서로의 파라미터를 참조하는 순환 의존은 허용되지 않습니다.

파라미터 키가 겹칠 때의 동작은 `goTemplate` 설정에 따라 다릅니다. 이 부분은 문서에 한 줄로 적혀 있어 놓치기 쉽습니다.

```text
goTemplate: false인 경우
CombineStringMaps가 같은 키에 다른 값을 보면 에러로 중단
"found duplicate key <key> with different value, a: <a값> ,b: <b값>"

goTemplate: true인 경우
mergo.Merge(WithOverride)로 합치며, 먼저 들어온 첫 번째 자식의 값이 남는다
```

그래서 `goTemplate: true`로 Matrix를 쓰면 같은 키가 충돌해도 조용히 한쪽이 이깁니다. 문서의 "한 자식의 파라미터를 다른 자식에서 덮어쓰기" 예제는 첫 번째 자식에 단계별(stage) 값을, 두 번째 자식에 전역(global) 값을 두고 첫 번째가 이기도록 배치합니다. 이 때문에 Git generator 두 개를 Matrix에 넣으면 `path` 관련 키가 조용히 섞일 수 있습니다. 문서는 이 경우 반드시 `pathParamPrefix`를 붙이라고 안내합니다.

`goTemplate: false`(fasttemplate)에서는 같은 충돌이 에러로 드러나므로, 오히려 문제를 빨리 발견하려면 `pathParamPrefix`를 습관처럼 붙이는 편이 좋습니다.

**Merge generator**는 첫 번째 generator(기본)가 만든 파라미터 집합에, 뒤의 generator들이 만든 집합 중 `mergeKeys` 값이 같은 것을 덮어씌웁니다. 매칭되지 않는 집합은 버려집니다. 우선순위는 뒤쪽 generator가 높습니다. 즉 generator 3이 generator 2를, generator 2가 generator 1(기본)을 이깁니다.

```yaml
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - merge:
      mergeKeys:
      - server
      generators:
      - clusters:
          values:
            kafka: 'true'
            redis: 'false'
      - clusters:
          selector:
            matchLabels:
              use-kafka: 'false'
          values:
            kafka: 'false'
      - list:
          elements:
          - server: https://2.4.6.8
            values.redis: 'true'
  template:
    metadata:
      name: '{{.name}}'
    spec:
      project: '{{index .metadata.labels "environment"}}'
      source:
        repoURL: https://github.com/argoproj/argo-cd.git
        targetRevision: HEAD
        path: app
        helm:
          parameters:
          - name: kafka
            value: '{{.values.kafka}}'
          - name: redis
            value: '{{.values.redis}}'
      destination:
        server: '{{.server}}'
        namespace: default
```

Merge에서 자주 만나는 오류는 두 가지입니다.

- 한 generator 안에서 `mergeKeys`가 같은 파라미터 집합이 두 개 나오면 `the parameters from a generator were not unique by the given mergeKeys, Merge requires all param sets to be unique. Duplicate key was ...`로 실패합니다. 기본 generator인 Cluster generator에서 같은 서버가 중복 등록된 경우가 대표적입니다.
- `goTemplate: true`에서는 `values.selector`처럼 중첩된 값을 `mergeKeys`로 쓰는 것이 아직 지원되지 않습니다. 문서 제한 사항에 명시되어 있습니다.

### 2.6 Post Selector: generator 결과를 한 번 더 거르기

generator 항목에는 `selector`를 붙일 수 있습니다. 모든 generator에 적용되는 후처리 필터로, generator가 만든 파라미터를 평탄화한 뒤 Kubernetes label selector 문법(`matchLabels`, `matchExpressions`, 연산자 `In`, `NotIn`, `Exists`, `DoesNotExist`)으로 거릅니다. 예를 들어 List generator에 `env: staging`, `env: prod` 요소를 두고 `selector.matchLabels.env: staging`을 붙이면 staging 요소만 남습니다. 값은 라벨 값 규칙보다 넓게 받도록 자체 구현한 selector를 쓰므로 URL 같은 값도 매칭할 수 있습니다.

---

## 3. 템플릿과 파라미터: goTemplate, 이름, templatePatch

### 3.1 goTemplate: true와 missingkey=error

ApplicationSet은 원래 fasttemplate(`{{cluster}}` 형태)을 썼고, 공식 문서는 fasttemplate을 Go Template으로 대체할 예정이라고 적습니다. `spec.goTemplate: true`를 켜면 Go `text/template` 문법(`{{ .cluster }}`)을 씁니다. 이때 사용할 수 있는 것과 없는 것은 다음과 같습니다.

| 항목 | 내용 |
| --- | --- |
| 기본 문법 | Go `text/template`, 필드는 `{{ .name }}`, 중첩은 `{{ .path.basename }}` |
| 함수 라이브러리 | Sprig 함수 대부분. 단 `env`, `expandenv`, `getHostByName`은 제외 |
| 추가 함수 | `normalize`(253자 제한, 소문자 영숫자와 `-`, `.`만 남겨 DNS 이름으로 정리), `slugify`(단어를 자르지 않는 스마트 절단, 최대 길이와 스마트 절단 여부 인자), Helm 유사 함수 `toYaml`, `fromYaml`, `fromYamlArray`, `tpl` |
| 옵션 | `goTemplateOptions: ["missingkey=error"]` 권장. 정의되지 않은 키를 조용히 무시하지 않고 에러로 보고 |
| 제한 | 문자열 필드에만 적용. 불리언 필드(`useCredentials`), 객체 필드(`syncPolicy`)는 템플릿 불가. `{{range}}` 같은 제어 키워드는 필드 하나 안에서 열고 닫아야 함 |
| 서명 검증 | 템플릿으로 만든 `project` 필드에는 Git generator의 서명 검증이 지원되지 않음 |

fasttemplate에서 Go Template으로 옮길 때 바꿔야 하는 경로 파라미터는 문서의 마이그레이션 표와 같습니다.

| fasttemplate | goTemplate: true |
| --- | --- |
| `{{path}}` | `{{ .path.path }}` |
| `{{path.basename}}` | `{{ .path.basename }}` |
| `{{path.filename}}` | `{{ .path.filename }}` |
| `{{path.basenameNormalized}}` | `{{ .path.basenameNormalized }}` |
| `{{path.filenameNormalized}}` | `{{ .path.filenameNormalized }}` |
| `{{path[n]}}` | `{{ index .path.segments n }}` |
| `{{values}}`(파일 generator) | `{{ .values }}` |

Cluster generator에서도 `{{ metadata.labels.my-label }}`이 `{{ index .metadata.labels "my-label" }}`로 바뀝니다. 라벨 키에 `/`가 들어가면 점 표기법으로 쓸 수 없어 `index`가 필수입니다.

값이 비어 있을 수 있는 파라미터는 `dig`로 기본값을 주어야 `missingkey=error`와 충돌하지 않습니다. 문서 예제는 `{{.cluster}}{{dig "nameSuffix" "" .}}`처럼 씁니다.

> 새 ApplicationSet는 `goTemplate: true`와 `goTemplateOptions: ["missingkey=error"]`를 함께 켜는 것을 권장합니다. 정의되지 않은 키를 조용히 빈 문자열로 넘기면 Application 이름이 비거나 같은 이름이 중복되어 3.2절의 검증 에러로 이어집니다.

ApplicationSet을 Helm 차트 안에 넣어 배포하는 경우도 주의해야 합니다. Helm이 차트를 렌더링할 때 `{{ }}`를 먼저 처리하므로, `{{ "guestbook" | normalize }}`는 Helm에서 `function "normalize" not defined` 오류가 나고 `{{.cluster}}`는 Helm이 빈 문자열로 바꿔 버립니다. 이때는 `{{`{{ .cluster | normalize }}`}}`처럼 Helm 문자열 리터럴로 감싸야 합니다.

### 3.2 Application 이름: metadata.name이 계약이다

ApplicationSet 컨트롤러는 생성한 Application을 이름으로 추적합니다. 그래서 렌더링 결과의 `metadata.name`은 반드시 구체적인 값이어야 합니다. 소스의 검증 코드와 오류 메시지는 이 계약을 분명히 보여 줍니다.

- 이름이 비면 `ApplicationSet <이름> contains an application with no name; a name must be set in the template's metadata.name or via a templatePatch (generateName is not supported)`로 거부됩니다. `generateName`은 API 서버가 임의 이름을 붙이므로 다음 reconcile에서 다시 찾을 수 없어 지원하지 않습니다.
- 이름이 겹치면 `ApplicationSet <이름> contains applications with duplicate name: <앱 이름>`으로 거부됩니다. List나 Matrix의 두 조합이 같은 이름을 만들 때 생깁니다.

이름은 파라미터를 조합해 만들기 때문에 조합이 바뀌면 이름도 바뀝니다. 클러스터 이름이 바뀌거나 이름 템플릿을 수정하면 컨트롤러는 기존 Application을 삭제하고 새 이름으로 Application을 만듭니다. 이 순간 `preserveResourcesOnDeletion`이 `false`이고 Application에 `resources-finalizer.argocd.argoproj.io`가 붙어 있으면, 이름이 바뀐 Application과 연결된 클러스터 리소스가 삭제될 수 있습니다. 4.4절에서 설명하는 대로 Application 이름은 가능한 한 안정적으로 유지하고, 부득이하게 바꿀 때는 `preserveResourcesOnDeletion`이나 동기화 정책을 먼저 점검하세요. 밑줄이나 대문자가 섞인 파라미터는 `normalize`나 `slugify`로 정리하고, Matrix에서는 `name`을 만들 때 두 자식의 구분 값을 반드시 포함하세요.

### 3.3 templatePatch: 문자열 필드 밖의 조건부 로직

Go Template은 문자열 필드에만 적용되므로 `syncPolicy.automated` 같은 객체나 `prune` 같은 불리언을 파라미터로 조건부로 바꿀 수 없습니다. 이 한계를 우회하는 기능이 `spec.templatePatch`입니다. `templatePatch`는 YAML 또는 JSON 문자열로, 파라미터로 렌더링한 뒤 Application 템플릿에 패치로 적용됩니다.

```yaml
spec:
  goTemplate: true
  generators:
  - list:
      elements:
        - cluster: engineering-dev
          url: https://kubernetes.default.svc
          autoSync: true
          prune: true
          valueFiles:
            - values.large.yaml
            - values.debug.yaml
  template:
    metadata:
      name: '{{ .nameNormalized }}-deployment'
    spec:
      project: "default"
      source:
        repoURL: https://github.com/infra-team/cluster-deployments.git
        targetRevision: HEAD
        path: guestbook/{{ .nameNormalized }}
      destination:
        server: '{{ .server }}'
        namespace: guestbook
  templatePatch: |
    spec:
      source:
        helm:
          valueFiles:
          {{- range $valueFile := .valueFiles }}
            - {{ $valueFile }}
          {{- end }}
    {{- if .autoSync }}
      syncPolicy:
        automated:
          prune: {{ .prune }}
    {{- end }}
```

`templatePatch`를 쓸 때 지켜야 할 조건과 함정이 있습니다.

- **`goTemplate: true`에서만 동작합니다.** fasttemplate 모드에서는 패치가 적용되지 않습니다.
- **`templatePatch`로 `spec.project`는 바꿀 수 없습니다.** 프로젝트는 `template.spec.project`에서 정해야 합니다.
- **패치는 패치일 뿐 병합 템플릿이 아닙니다.** `spec:`처럼 빈 필드를 두면 기존 필드를 지우는 결과가 될 수 있습니다(공식 이슈 #17040 사례).
- **입력이 신뢰할 수 없다면 템플릿 인젝션이 열립니다.** 문서는 외부 입력을 그대로 `templatePatch`에 넣지 말고 `toJson`을 거칠 것을 권합니다. Matrix의 두 번째 자식이 만든 파라미터가 `templatePatch`로 들어간다면 이 경로를 점검해야 합니다.

### 3.4 generator별 template override

`spec.template` 외에 generator 항목에도 `template`을 둘 수 있습니다. 이는 `spec.template`에 대한 패치처럼 동작합니다. 두 템플릿에 같은 필드가 있으면 generator의 값이 이깁니다. 단, 2.5절에서 본 것처럼 Matrix와 Merge의 자식 generator에 붙인 `template`은 처리되지 않습니다.

---

## 4. syncPolicy 주의점: 이름이 같은 두 syncPolicy를 구분하라

이 글의 제목이 가리키는 부분입니다. ApplicationSet manifest에서 `syncPolicy`라는 이름은 두 곳에 나오고, 둘은 전혀 다른 필드입니다. 이 둘을 섞으면 "분명 자동 동기화를 켰는데 왜 Application이 OutOfSync로만 보이지" 같은 상황이 됩니다.

### 4.1 ApplicationSet.spec.syncPolicy와 Application.spec.syncPolicy

| 위치 | 필드 | 의미 |
| --- | --- | --- |
| `spec.syncPolicy` (ApplicationSet 수준) | `applicationsSync`, `preserveResourcesOnDeletion` | 컨트롤러가 생성된 Application을 얼마나 수정/삭제할지, ApplicationSet 삭제 시 리소스를 보존할지 |
| `template.spec.syncPolicy` (Application) | `automated`(`prune`, `selfHeal`), `syncOptions`, `retry`, `managedNamespaceMetadata` | 생성된 각 Application의 Argo CD 동기화 정책 |

ApplicationSet의 CRD 스키마를 보면 `spec.syncPolicy` 아래에는 정확히 두 필드만 있습니다. `applicationsSync`(enum: `create-only`, `create-update`, `create-delete`, `sync`)와 `preserveResourcesOnDeletion`(boolean)입니다. 그래서 아래처럼 ApplicationSet 수준에 `automated`를 적는 실수가 흔합니다.

```yaml
# 잘못된 예: ApplicationSet.spec.syncPolicy에는 automated가 없다
spec:
  syncPolicy:
    automated:        # CRD 스키마에 없는 필드
      prune: true
      selfHeal: true
  template:
    spec:
      # 여기에는 syncPolicy가 없다
      project: default
```

CRD에 없는 필드는 API 서버의 구조적 스키마 정리에 의해 잘려 나가고(kubectl의 strict field validation을 켜면 그때 거부됩니다), 컨트롤러는 `automated`가 없는 template으로 Application을 만듭니다. 결과적으로 Application 목록에는 앱이 잘 생기지만 자동 동기화는 켜지지 않고, 사용자는 계속 수동 Sync 버튼을 눌러야 합니다. 올바른 위치는 `spec.template.spec.syncPolicy`입니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  # ApplicationSet 수준: 컨트롤러 정책과 삭제 시 리소스 보존
  syncPolicy:
    applicationsSync: create-update
    preserveResourcesOnDeletion: false
  generators:
  - clusters:
      selector:
        matchLabels:
          argocd.argoproj.io/secret-type: cluster
  template:
    metadata:
      name: '{{.name}}-guestbook'
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps/
        targetRevision: HEAD
        path: guestbook
      destination:
        server: '{{.server}}'
        namespace: guestbook
      # Application 수준: 실제 동기화 동작
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
        - CreateNamespace=true
```

> ApplicationSet 수준 `spec.syncPolicy`에는 `applicationsSync`와 `preserveResourcesOnDeletion`만 둘 수 있습니다. 자동 동기화(`automated`), `prune`, `selfHeal`, `syncOptions`, `retry`는 모두 `spec.template.spec.syncPolicy` 아래에 적어야 합니다.

한 가지 더: `template.spec.syncPolicy.automated`를 비워 두면 생성된 Application은 OutOfSync 상태로 생성되고 사람이 동기화할 때까지 기다립니다. 문서의 Controlling-Resource-Modification 페이지는 ApplicationSet 변경이 클러스터 리소스로 전파되는 경로를 Argo CD의 automated sync 설정이 담당한다고 명시하며, 일시적으로 업데이트를 멈추고 싶으면 template에서 `automated`를 떼어 놓으라고 안내합니다.

### 4.2 applicationsSync: 컨트롤러가 생성된 Application을 얼마나 건드릴 수 있는가

`applicationsSync`는 Generator가 만든 desired Application 목록과 현재 클러스터의 Application을 비교해 컨트롤러가 어떤 작업을 허용할지 정합니다. 소스의 `ApplicationsSyncPolicy` 메서드를 기준으로 정리하면 다음과 같습니다.

| 값 | 생성 | 수정 | 삭제 | 쓰임 |
| --- | --- | --- | --- | --- |
| `sync`(기본) | 가능 | 가능 | 가능 | Generator 결과와 항상 일치시킴 |
| `create-only` | 가능 | 불가 | 불가 | Application을 한 번 만든 뒤 수동 관리 |
| `create-update` | 가능 | 가능 | 불가 | 삭제만 막음 |
| `create-delete` | 가능 | 불가 | 가능 | 수정만 막음 |

정책 해석은 컨트롤러 플래그와 우선순위가 있습니다. 소스 기준 동작은 이렇습니다.

- 컨트롤러 플래그 `--policy`가 비어 있으면 기본 정책은 `sync`이고, `--enable-policy-override`의 기본값은 `policy == ""`이라 참이 됩니다. 그래서 ApplicationSet마다 `spec.syncPolicy.applicationsSync`로 정책을 지정하면 그 값이 쓰입니다.
- 운영자가 컨트롤러에 `--policy create-only`처럼 값을 직접 지정하면 정책은 컨트롤러 값이 되고, `--enable-policy-override`의 기본값이 거짓이 됩니다. 이때 ApplicationSet의 `applicationsSync`는 무시됩니다. ApplicationSet별 지정을 허용하려면 `--enable-policy-override`를 명시적으로 켜야 합니다.
- ConfigMap으로는 `applicationsetcontroller.policy`, `applicationsetcontroller.enable.policy.override`(환경 변수 `ARGOCD_APPLICATIONSET_CONTROLLER_ENABLE_POLICY_OVERRIDE`)에 대응합니다.

여기서 중요한 경고가 문서에 두 번 반복됩니다. `create-only`와 `create-update`는 컨트롤러가 desired 목록에서 빠진 Application을 "삭제하지 않겠다"는 뜻일 뿐입니다. ApplicationSet 자체를 삭제할 때 Kubernetes가 ownerReference를 따라 자식 Application을 지우는 것은 막지 못합니다. 문서는 이 경우 ApplicationSet에 `resources-finalizer.argocd.argoproj.io` 파이널라이저를 걸고 background cascading deletion을 써야 보존을 기대할 수 있다고 설명합니다(foreground cascading이면 보장되지 않음). 즉, "컨트롤러의 삭제 정책"과 "ApplicationSet 삭제 시 GC"는 다른 계층의 문제입니다.

정책과 삭제의 상호작용에서 놓치기 쉬운 점이 하나 더 있습니다. 컨트롤러의 `deleteInCluster`는 `validApps`가 아니라 검증을 거치기 전의 `generatedApplications` 목록을 기준으로 삭제합니다. 그래서 검증 에러가 난 Application도 desired 목록에는 있으므로 삭제되지 않습니다. 반대로 generator에서 파라미터가 사라지면(클러스터 Secret 삭제, Git 디렉터리 삭제, PR 닫힘) 그 Application은 `sync`나 `create-delete` 정책 아래에서 삭제됩니다. 이때 클러스터 리소스까지 지워지는지는 4.3절의 `preserveResourcesOnDeletion`이 결정합니다.

### 4.3 preserveResourcesOnDeletion: ApplicationSet을 지웠을 때 클러스터 리소스가 남는가

기본 동작은 "ApplicationSet, Application, 클러스터 리소스의 수명이 같다"입니다. 공식 Application Deletion 문서와 소스를 합치면 경로는 이렇습니다.

1. ApplicationSet 컨트롤러는 생성한 Application마다 `metadata.ownerReferences`로 ApplicationSet을 가리키는 controller 참조를 겁니다(`SetControllerReference`).
2. 템플릿을 렌더링할 때(`RenderTemplateParams`) ApplicationSet 수준 `syncPolicy`가 없거나 `preserveResourcesOnDeletion`이 거짓이고, 렌더링된 Application에 아직 finalizer가 없으면 `resources-finalizer.argocd.argoproj.io`를 붙입니다.
3. ApplicationSet을 삭제하면 ownerReference를 따라 Application이 삭제되고, Application에 붙은 `resources-finalizer.argocd.argoproj.io`가 Argo CD의 삭제 파이널라이저 동작으로 이어져 클러스터의 Deployment, Service 등이 삭제됩니다.

여기서 주의점의 핵심은 ApplicationSet 수준 `syncPolicy.preserveResourcesOnDeletion: true`입니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
  namespace: argocd
spec:
  syncPolicy:
    preserveResourcesOnDeletion: true
  generators:
  - list:
      elements:
      - cluster: engineering-dev
        url: https://1.2.3.4
  template:
    metadata:
      name: '{{.cluster}}-guestbook'
    spec:
      project: default
      source:
        repoURL: https://github.com/infra-team/cluster-deployments.git
        targetRevision: HEAD
        path: guestbook/{{.cluster}}
      destination:
        server: '{{.url}}'
        namespace: guestbook
```

이 값을 `true`로 두면 렌더링 단계에서 Application에 `resources-finalizer.argocd.argoproj.io`를 붙이지 않습니다. ApplicationSet을 삭제하면 ownerReference로 Application 오브젝트는 삭제되지만, 그 Application이 배포했던 클러스터 리소스는 deletion finalizer가 없으므로 남습니다. 즉 "ApplicationSet만 지우고 클러스터는 그대로 두고 싶다"는 요구에 맞는 옵션입니다. 문서에는 `syncPolicy.preserveResourcesOnDeletion`을 `true`로 두면 finalizer가 Application에 추가되지 않는다고 명시되어 있습니다.

이 옵션을 둘러싼 함정이 네 가지 있습니다.

- **ApplicationSet 수준의 `syncPolicy`에 둬야 합니다.** `template.spec.syncPolicy`는 Application의 동기화 정책이고, 이 필드는 ApplicationSet 스펙의 필드입니다. 위치를 바꾸면 CRD 스키마에서 잘립니다.
- **`kubectl delete applicationset --cascade=orphan`은 리소스 보존이 아닙니다.** cascade를 orphan으로 주면 Application이 GC로 삭제되는 것은 막을 수 있지만, 각 Application에는 여전히 `resources-finalizer.argocd.argoproj.io`가 붙어 있습니다. 공식 문서는 이 상태에서 나중에 Application을 삭제하면 그 클러스터 리소스가 삭제된다고 경고합니다. 정말 리소스를 남기려면 `preserveResourcesOnDeletion: true`를 쓰거나 Application의 finalizer를 직접 관리해야 합니다.
- **템플릿에 finalizer를 직접 적으면 `resources-finalizer`가 자동으로 붙지 않습니다.** 소스의 조건은 `(syncPolicy == nil || !PreserveResourcesOnDeletion) && len(replacedTmpl.Finalizers) == 0`입니다. 예를 들어 `template.metadata.finalizers`에 Argo CD의 pre-delete나 post-delete 훅용 파이널라이저를 직접 지정하면, `preserveResourcesOnDeletion`이 거짓이어도 컨트롤러는 `resources-finalizer.argocd.argoproj.io`를 추가하지 않습니다. 훅 파이널라이저를 쓰면서 삭제 동작을 기대했다면 그 차이를 확인해야 합니다.
- **보존은 되돌릴 수 있는 취소가 아닙니다.** `preserveResourcesOnDeletion`은 ApplicationSet을 지울 때만 작동합니다. ApplicationSet에서 클러스터 하나를 빼거나 Git 디렉터리를 지워 파라미터가 사라진 경우에도 같은 규칙이 적용되므로, `true`인 상태에서는 그 Application이 배포했던 리소스가 고아가 됩니다. 반대로 `false`인 상태라면 파라미터가 사라지는 순간 클러스터 리소스까지 정리됩니다. 삭제 정책과 함께 운영 의도를 분명히 정해야 합니다.

> `preserveResourcesOnDeletion: true`는 클러스터 리소스만 남기고 Application 오브젝트는 ownerReference로 삭제합니다. `kubectl delete --cascade=orphan`으로 대신할 수 없습니다. Application에 남은 `resources-finalizer.argocd.argoproj.io`는 나중에 Application을 지울 때 클러스터 리소스를 함께 지웁니다.

ApplicationSet에 `resources-finalizer.argocd.argoproj.io`를 직접 붙이는 용도는 다릅니다. 이는 4.2절에서 본 "create-only/create-update 정책을 쓰면서 ApplicationSet 삭제 시 Application을 남기고 싶을 때" 쓰는 장치입니다. 컨트롤러는 ApplicationSet의 `deletionTimestamp`를 보고 정책이 삭제를 허용하지 않으면 생성된 Application에서 ownerReference를 떼어낸 뒤 ApplicationSet의 finalizer를 제거합니다. 문서는 이때 background cascading deletion을 써야 안전하다고 적습니다. 두 finalizer(ApplicationSet에 붙이는 것과 Application에 붙는 `resources-finalizer`)의 이름이 같지만 위치가 다르므로 구분해야 합니다.

### 4.4 RollingSync(Progressive Syncs): 순서를 정하고 싶을 때

클러스터를 dev, staging, prod 순서로 나눠 배포하고 싶다면 `spec.strategy`의 `RollingSync`를 씁니다. Progressive Syncs는 v3.3.0부터 Beta이고 기본은 비활성화입니다(`applicationsetcontroller.enable.progressive.syncs: "false"`). `--enable-progressive-syncs` 플래그, `ARGOCD_APPLICATIONSET_CONTROLLER_ENABLE_PROGRESSIVE_SYNCS=true`, 또는 `argocd-cmd-params-cm`의 ConfigMap 키로 켭니다.

동작 규칙은 문서와 소스를 기준으로 다음과 같습니다.

- 생성/수정은 `strategy.type`(`AllAtOnce` 기본, `RollingSync`)이, 삭제는 `strategy.deletionOrder`(`AllAtOnce` 기본, `Reverse`)가 정합니다.
- RollingSync의 각 스텝은 생성된 Application의 라벨을 `matchExpressions`로 고릅니다. 한 스텝 안의 여러 표현식은 AND, `In`/`NotIn`의 값 목록은 OR로 동작하며 `NotIn`이 우선합니다.
- 스텝 안의 모든 Application이 `Healthy`가 되어야 다음 스텝으로 넘어갑니다.
- `maxUpdate`는 한 번에 갱신할 개수 또는 비율입니다. 기본 100%(제한 없음), `0`이면 그 스텝은 아무것도 갱신하지 않습니다. 퍼센트는 내림하되 0보다 크면 최소 1개를 갱신합니다. 음수 같은 잘못된 값은 1개씩 갱신하며 `InvalidRolloutConfig` 조건을 남깁니다.
- RollingSync는 생성된 모든 Application의 자동 동기화를 강제로 끕니다. template에 `syncPolicy.automated`가 켜져 있으면 컨트롤러 로그에 경고가 찍힙니다. 동기화 버튼을 누른 것과 같은 방식으로 Application의 `status.operation` 필드를 설정하므로 Sync Window를 존중합니다.
- 어떤 스텝에도 걸리지 않은 Application은 RollingSync가 동기화하지 않으므로 CLI나 UI에서 직접 동기화해야 합니다.
- `deletionOrder: Reverse`는 `type: RollingSync`와 `rollingSync.steps`가 있어야 하며, 스텝의 역순으로 Application을 삭제합니다. 이 옵션을 쓰면 컨트롤러가 ApplicationSet에 `resources-finalizer.argocd.argoproj.io`를 자동으로 추가하고, 모든 Application이 삭제되기 전까지 이 finalizer를 떼지 않습니다.

```yaml
spec:
  strategy:
    type: RollingSync
    deletionOrder: Reverse
    rollingSync:
      steps:
      - matchExpressions:
        - key: envLabel
          operator: In
          values:
          - env-dev
      - matchExpressions:
        - key: envLabel
          operator: In
          values:
          - env-qa
        maxUpdate: 0
      - matchExpressions:
        - key: envLabel
          operator: In
          values:
          - env-prod
        maxUpdate: 10%
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  template:
    metadata:
      name: '{{.cluster}}-guestbook'
      labels:
        envLabel: '{{.env}}'
    spec:
      project: my-project
      source:
        repoURL: https://github.com/infra-team/cluster-deployments.git
        targetRevision: HEAD
        path: guestbook/{{.cluster}}
      destination:
        server: '{{.url}}'
        namespace: guestbook
```

여기서 `envLabel`은 생성된 Application의 라벨이므로 `template.metadata.labels`에 넣어야 합니다. `strategy`는 controller가 Application을 만들거나 갱신하는 순서에만 관여하고, 한 Application이 배포하는 클러스터 리소스의 동기화 순서(파드 롤아웃, Sync Wave)는 Argo CD의 syncPolicy와 훅이 담당합니다.

### 4.5 드리프트와 무한 패치: ignoreApplicationDifferences, preservedFields

ApplicationSet 컨트롤러는 매 reconcile마다 desired Application과 라이브 Application을 비교하고, 다르면 MergePatch로 맞춥니다. 그래서 사람이 Application에 직접 붙인 라벨, 어노테이션, spec 변경은 대부분 다음 reconcile에서 되돌아갑니다. 이를 일부 허용하는 장치가 `ignoreApplicationDifferences`와 `preservedFields`입니다.

`ignoreApplicationDifferences`는 비교 시 무시할 필드를 `jsonPointers` 또는 `jqPathExpressions`로 지정합니다. `name`을 붙이면 특정 Application에만 적용하고 생략하면 모든 Application에 적용합니다. 문서의 대표적인 사용법은 특정 Application의 자동 동기화를 잠시 끄는 것입니다.

```yaml
spec:
  ignoreApplicationDifferences:
  - jsonPointers:
    - /spec/syncPolicy
  - name: some-app
    jqPathExpressions:
    - .spec.source.helm.values
```

다만 MergePatch의 한계가 있습니다. MergePatch는 리스트를 통째로 교체하므로, 리스트 안의 필드를 무시하는 규칙은 다른 필드나 다른 요소가 바뀔 때 함께 덮어써집니다. 문서의 예에서는 `sources` 배열의 첫 번째 저장소 `targetRevision`을 무시해 두어도, 두 번째 저장소의 `targetRevision`을 바꾸면 배열 전체가 교체되어 첫 번째 저장소의 값이 ApplicationSet 값으로 되돌아갑니다. 공식 이슈 #15975에서 이 한계를 논의 중이라고 문서는 적습니다.

`preservedFields`는 annotations와 labels 이름 목록을 받아, ApplicationSet 템플릿에 없는 값이라도 reconcile 때 지우지 않습니다. 기본으로도 Argo CD notifications 관련 어노테이션과 refresh, hydrate 어노테이션, pre-delete와 post-delete 파이널라이저는 보존됩니다. 컨트롤러 전역으로는 `ARGOCD_APPLICATIONSET_CONTROLLER_GLOBAL_PRESERVED_ANNOTATIONS`와 `ARGOCD_APPLICATIONSET_CONTROLLER_GLOBAL_PRESERVED_LABELS`(플래그 `--preserved-annotations`, `--preserved-labels`)로 같은 일을 합니다.

어떤 패치가 적용되는지 눈으로 보고 싶으면 `argocd-cmd-params-cm`에서 `applicationsetcontroller.log.level: debug`로 올리면 컨트롤러가 패치 JSON을 로그로 남깁니다. 변경 미리보기는 dry-run 생성으로 할 수 있습니다.

```bash
argocd appset create --dry-run ./appset.yaml -o json | jq -r '.status.resources[].name'
```

이 명령은 ApplicationSet이 이미 있어도 없어도 현재 설정으로 어떤 Application이 관리될지 `status.resources`에 채워 돌려줍니다. 단, `project` 필드를 템플릿으로 만드는 ApplicationSet은 API 서버가 거부하므로 CLI 미리보기와 `--dry-run`이 모두 동작하지 않습니다. 그런 ApplicationSet은 `kubectl apply`나 GitOps 도구로 직접 클러스터에 적용해야 하고, 미리보기는 컨트롤러가 reconcile한 뒤의 `status.resources`로 대신해야 합니다.
---

## 5. ApplicationSet이 Application을 안 만들 때: 상태와 로그 읽기

### 5.1 status.conditions와 status.health

ApplicationSet의 상태는 Application처럼 Sync와 Health 두 축이 아니라, 컨트롤러가 남기는 조건(`status.conditions`) 목록입니다. 소스에 정의된 조건 타입은 `ErrorOccurred`, `ParametersGenerated`, `ResourcesUpToDate`, `RolloutProgressing`, `InvalidRolloutConfig`입니다. 컨트롤러는 이 조건들로 `status.health`를 계산합니다.

| 우선순위 | 조건 | 결과 health |
| --- | --- | --- |
| 1 | `ErrorOccurred`가 `True` | `Degraded`(조건 메시지가 그대로 health 메시지) |
| 2 | `RolloutProgressing`이 `True` | `Progressing` |
| 3 | `ResourcesUpToDate`가 `True` | `Healthy`("All applications have been generated successfully") |
| 4 | 그 외, 조건이 비었거나 아무것도 참이 아님 | `Unknown` |

`ErrorOccurred`의 `reason` 값이 원인 분류를 알려 줍니다. 소스의 상수는 `ApplicationGenerationFromParamsError`(generator 에러), `RenderTemplateParamsError`(템플릿 렌더링 에러), `ApplicationValidationError`(검증 에러), `CreateApplicationError`, `UpdateApplicationError`, `DeleteApplicationError`, `RefreshApplicationError`, `ApplicationSetRolloutError`(progressive sync 설정 문제) 등입니다. 성공적으로 모두 반영되면 `ResourcesUpToDate`가 `True`, `reason`은 `ApplicationSetUpToDate`가 됩니다.

`status.resources`에는 컨트롤러가 현재 관리 중인 Application 목록이 들어가고, 개수가 `--max-resources-status-count`(기본 5000, ConfigMap 키 `applicationsetcontroller.status.max.resources.count`)를 넘으면 목록은 잘리고 `status.resourcesCount`에 전체 수가 남습니다. 문서는 이 목록이 reconcile 이후에 쓰이므로 실패한 뒤에는 오래되었거나 비어 있을 수 있다고 설명합니다. `status.applicationStatus`는 RollingSync(progressive sync)를 쓸 때만 채워지고, 기능을 끄면 컨트롤러가 비웁니다.

상태를 확인하는 명령은 다음과 같습니다.

```bash
kubectl get applicationset -n argocd

kubectl get applicationset guestbook -n argocd \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'

kubectl get applicationset guestbook -n argocd \
  -o jsonpath='{.status.health.status} {.status.resourcesCount}{"\n"}'

argocd appset get guestbook
```

### 5.2 자주 보는 오류 메시지와 원인

컨트롤러가 남기는 메시지는 소스의 `fmt.Errorf` 문구를 그대로 담습니다. 아래 표는 v3.6.7 소스 기준으로 자주 만나는 문장을 정리한 것입니다. Matrix나 Merge 안에서 난 에러는 바깥에서 `error failed to get params for first generator in matrix generator: ...`처럼 wrapping되어 앞에 문장이 더 붙을 수 있습니다.

| 메시지(핵심 부분) | 원인 | 조치 |
| --- | --- | --- |
| `contains an application with no name; a name must be set in the template's metadata.name or via a templatePatch (generateName is not supported)` | 이름 템플릿이 빈 값으로 렌더링됨 | `metadata.name`에 실제 값이 들어오게 고치고 `missingkey=error`로 원인 파라미터 확인 |
| `contains applications with duplicate name: <name>` | List나 Matrix 조합에서 같은 이름이 두 번 생성됨 | 이름에 클러스터 이름이나 디렉터리 이름처럼 조합을 구분하는 값을 넣음 |
| `application references project <project> which does not exist` | 템플릿으로 만든 `project` 값이 틀렸거나 AppProject가 없음 | AppProject 생성 또는 파라미터 수정. 템플릿 `project`는 소스 통제 대상 |
| `application destination spec is invalid: ...` | `destination`의 클러스터를 찾지 못했거나 `name`과 `server`를 둘 다 지정 | 클러스터 등록 확인, `name` 또는 `server` 중 하나만 사용 |
| `found less than two generators, Matrix support only two` / `found more than two generators, Matrix support only two` | Matrix 자식 개수가 2개가 아님 | 자식 두 개로 정리 |
| `found more than one generator in matrix.Generators` | 배열 한 항목에 generator 두 개를 넣음 | 각 generator를 별도 배열 요소로 분리 |
| `found duplicate key <key> with different value, a: ... ,b: ...` | `goTemplate: false` Matrix에서 두 자식이 같은 키에 다른 값을 냄 | `pathParamPrefix` 지정 또는 첫 번째 자식 기준으로 값 정리 |
| `child generator generated no parameters` | 자식 generator 결과가 비어 있음 | Git 경로 패턴, selector, 필터 확인 |
| `the parameters from a generator were not unique by the given mergeKeys` | Merge의 한 generator 안에 mergeKey가 같은 세트가 둘 이상 | 기본 generator의 중복 제거, mergeKey 조정 |
| `error parsing label selector: ...` | generator의 `selector` 문법 오류 | `matchExpressions`의 연산자와 values 확인 |
| `No steps defined for rollout` | RollingSync인데 `rollingSync.steps`가 비어 있음 | 스텝 정의 추가 |
| `contains unrecognized generators: ...` | 오타 등으로 알 수 없는 generator 필드 사용 | 오타 수정. 이 문장은 조건이 아니라 경고 로그로만 남음 |

검증 에러의 동작도 기억해 둘 만합니다. 이름 누락, 이름 중복, project 없음, destination 무효는 `validateGeneratedApplications`에서 Application별 에러로 모이고, 그 Application들만 건너뛴 채 나머지 유효한 Application은 생성됩니다. 조건 메시지에는 에러 하나가 대표로 실리고, 여러 개면 `(and N more)`가 뒤에 붙습니다. 반면 generator나 템플릿 렌더링이 에러를 내면 이번 reconcile은 아무 Application도 만들지 못하고 조건만 남깁니다. 두 경우 모두 `ReconcileRequeueOnValidationError` 상수에 따라 3분 뒤 재시도합니다.

### 5.3 갱신 주기와 즉시 반영

"Git에 푸시했는데 Application이 안 생긴다"는 문의의 상당수는 장애가 아니라 기본 폴링 주기입니다. generator별 requeue 기본값과 트리거를 정리하면 다음과 같습니다.

| generator | 기본 requeue | 즉시 반영 경로 |
| --- | --- | --- |
| Git, OCI | 3분(전역 requeue 설정으로 변경) | `requeueAfterSeconds`, `application-set-refresh` 어노테이션, `/api/webhook` |
| Cluster Decision Resource | 3분 | `requeueAfterSeconds` |
| Pull Request, SCM Provider, Plugin | 30분 | `requeueAfterSeconds`, PR 웹훅(PR generator) |
| List | 없음 | ApplicationSet 자체 변경 이벤트 |
| Cluster | 없음 | 클러스터 Secret 생성/수정/삭제 이벤트 |

Cluster generator가 requeue 타이머를 두지 않는 이유는 소스 주석에 있습니다. 클러스터 Secret이 바뀌면 `clusterSecretEventHandler`가 관련 ApplicationSet을 큐에 넣기 때문입니다. 다만 이 핸들러는 클러스터 Secret 라벨(`argocd.argoproj.io/secret-type: cluster`)이 붙은 이벤트가 오면 클러스터 generator(또는 Matrix/Merge 안의 클러스터 generator)를 쓰는 ApplicationSet 목록을 훑어 모두 큐에 넣습니다. 클러스터가 아주 많고 ApplicationSet이 많으면 이 이벤트 처리가 부담이 될 수 있습니다.

> Git generator의 기본 폴링은 3분이고 PR, SCM Provider, Plugin의 기본 재조회는 30분입니다. 이 값보다 빠르게 반영될 것이라 기대하면 "ApplicationSet이 안 돈다"는 오해가 생깁니다.

즉시 반영을 위한 어노테이션과 웹훅은 Git, OCI generator에만 있습니다.

```bash
kubectl annotate applicationset guestbook -n argocd \
  argocd.argoproj.io/application-set-refresh=true --overwrite
```

이 어노테이션(`argocd.argoproj.io/application-set-refresh`)은 Git 참조를 revision 캐시 없이 직접 해석하게 하고, 컨트롤러가 reconcile 후에 지웁니다. 전역 requeue 기본값은 `applicationsetcontroller.requeue.after`(환경 변수 `ARGOCD_APPLICATIONSET_CONTROLLER_REQUEUE_AFTER`)로 바꿉니다. 웹훅은 ApplicationSet 컨트롤러가 별도 포트(기본 `:7000`, `--webhook-addr`)로 띄우는 서버가 `/api/webhook`에서 받습니다. Argo CD API 서버의 웹훅과는 다른 서버이고 서비스도 ClusterIP라서 외부에서 부르려면 Ingress를 따로 만들어야 합니다. 공유 시크릿을 쓰면 `argocd-secret`의 `webhook.github.secret`에 넣고 컨트롤러를 재시작해야 합니다. 웹훅 요청은 기본 50개까지 병렬로 처리합니다(`--webhook-parallelism-limit`).

대규모 ApplicationSet에서 처리량에 영향을 주는 플래그도 알아 두면 좋습니다.

- `--concurrent-reconciliations`(기본 10): 동시에 reconcile하는 ApplicationSet 수
- `--concurrent-application-updates`(기본 1, 최대 200): 한 reconcile 안에서 Application을 생성/수정/삭제하는 동시 작업 수. 기본값이 1이라 Application이 수백 개면 순차 처리됩니다.
- `--cache-sync-period`(기본 10시간): 컨트롤러 캐시를 강제로 다시 맞추는 주기

### 5.4 보안: ApplicationSet은 사실상 관리자 권한이다

공식 Security 문서는 ApplicationSet을 만드는 권한을 사실상 Argo CD 관리자 권한으로 봅니다. 이유는 세 가지입니다.

- ApplicationSet은 임의의 AppProject 아래에 Application을 만들 수 있습니다. 많은 설치에서 `default` 프로젝트가 Argo CD 자체 리소스(RBAC ConfigMap 포함)까지 다룰 수 있습니다.
- Application을 아주 많이, 아주 빠르게 만들고 지울 수 있습니다.
- 소스를 읽는 과정에서 권한 있는 정보를 밖으로 보낼 수 있습니다. 문서는 git generator가 Argo CD 네임스페이스의 Secret을 읽어 임의의 URL(`api` 필드)로 보낼 수 있다고 경고합니다.

그래서 Kubernetes RBAC 등으로 ApplicationSet 생성, 수정, 삭제는 관리자에게만 주어야 합니다. 관리자가 아니어도 generator의 소스(Git 저장소, SCM 조직, PR)에 접근할 수 있는 사람은 ApplicationSet의 동작을 바꿀 수 있으므로, 특히 `project` 필드를 템플릿으로 만들 때는 소스 진실(sources of truth)을 관리자가 통제해야 합니다. 이 경우 Git generator는 PR에 관리자 승인이 필요하고, Git generator의 서명 검증이 지원되지 않으며, 저장소 자격 증명은 project를 지정하지 않은 non-scoped 저장소여야 합니다.

AppSet in any namespace를 켤 때는 위험이 한 단계 커집니다. 다른 네임스페이스 사용자가 ApplicationSet을 만들 수 있으면 `scmProvider`나 `pullRequest` generator의 `api` 필드를 클러스터 내부 주소로 돌려 `tokenRef` Secret을 헤더로 받아내는 식의 탈취가 가능하기 때문입니다. 문서가 제시하는 통제는 다음과 같습니다.

- `applicationsetcontroller.allowed.scm.providers`(또는 `--allowed-scm-providers`)로 허용할 SCM API URL을 프로토콜까지 정확히 나열합니다. 이 목록에 없는 `api` URL은 거부됩니다. 다만 사용자 지정 API URL을 받지 않는 provider는 이 목록과 무관하게 허용됩니다.
- SCM/PR generator 자체가 필요 없으면 `applicationsetcontroller.enable.scm.providers: "false"`(`--enable-scm-providers=false`)로 끕니다.
- `applicationsetcontroller.enable.tokenref.strict.mode: "true"`(또는 `--token-ref-strict-mode`)를 켜면 `tokenRef`가 가리키는 Secret에 `argocd.argoproj.io/secret-type: scm-creds` 라벨이 있어야 합니다.
- 허용 네임스페이스는 `--applicationset-namespaces`(또는 `applicationsetcontroller.namespaces`)로 쉽게 지정합니다. 와일드카드(`app-team-*`)와 정규식(`/.../`)을 지원하고, 컨트롤러 자신의 네임스페이스는 목록에 자동으로 추가됩니다. 소스 기준으로 허용 네임스페이스가 두 개 이상(컨트롤러 네임스페이스 포함)이면 `--allowed-scm-providers`를 지정하거나 `--enable-scm-providers=false`를 주지 않는 한 컨트롤러가 시작 시 오류를 남기고 종료합니다.
- AppSet in any namespace는 App in any namespace가 같은 네임스페이스 목록으로 먼저 켜져 있어야 하고, 클러스터 스코프 Argo CD 설치에서만 동작합니다. 네임스페이스 사용자는 `clusters: {}`로 모든 클러스터를 볼 수 있으므로, 이를 막으려면 네임스페이스 스코프 설치나 OPA 정책이 필요합니다.

---

## 6. 실전 패턴: Git 디렉터리와 클러스터를 Matrix로 조합하기

지금까지의 내용을 하나의 ApplicationSet로 묶어 보겠습니다. Git 저장소의 `addons/*` 디렉터리마다, Argo CD에 등록된 모든 원격 클러스터에 애드온 Application을 만드는 구성입니다. 공식 문서의 Matrix 예제와 같은 구조에 이름 정규화, 라벨, 동기화 정책, 삭제 정책을 더했습니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: platform-addons
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  # ApplicationSet 수준: 컨트롤러가 Application을 어떻게 다룰지
  syncPolicy:
    applicationsSync: create-update
    preserveResourcesOnDeletion: false
  # 일시적으로 Application별 자동 동기화를 끌 수 있게 허용
  ignoreApplicationDifferences:
  - jsonPointers:
    - /spec/syncPolicy
  generators:
  - matrix:
      generators:
      - git:
          repoURL: https://github.com/example/platform.git
          revision: HEAD
          directories:
          - path: addons/*
      - clusters:
          selector:
            matchLabels:
              argocd.argoproj.io/secret-type: cluster
          values:
            env: default
  template:
    metadata:
      name: '{{.path.basenameNormalized}}-{{.nameNormalized}}'
      labels:
        addon: '{{.path.basenameNormalized}}'
        cluster: '{{.nameNormalized}}'
    spec:
      project: platform
      source:
        repoURL: https://github.com/example/platform.git
        targetRevision: HEAD
        path: '{{.path.path}}'
      destination:
        server: '{{.server}}'
        namespace: '{{.path.basenameNormalized}}'
      # Application 수준: 실제 동기화 동작은 여기에
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
        - CreateNamespace=true
```

이 ApplicationSet를 운영에 올리기 전에 확인할 체크리스트는 다음과 같습니다.

- **이름이 안정적인가**: Application 이름에 클러스터 이름과 디렉터리 이름을 모두 넣고 `nameNormalized`, `path.basenameNormalized`로 Kubernetes 이름 규칙을 맞췄는가. 이름이 바뀌면 기존 Application이 삭제되고 새로 만들어지므로, 이름 템플릿 변경은 삭제와 같다고 생각해야 한다.
- **자동 동기화 위치가 맞는가**: `automated`, `prune`, `selfHeal`, `syncOptions`는 `template.spec.syncPolicy` 아래에 있는가. ApplicationSet 수준 `spec.syncPolicy`에는 `applicationsSync`와 `preserveResourcesOnDeletion`만 둔다.
- **삭제 의도가 명확한가**: ApplicationSet을 지울 때 클러스터 리소스까지 지울 것인지(`preserveResourcesOnDeletion: false`), Application만 지우고 리소스는 남길 것인지(`true`) 정했는가. `--cascade=orphan`으로 리소스 보존을 기대하지 않는다.
- **대상 클러스터가 걸러졌는가**: in-cluster나 특정 라벨 클러스터를 빼려면 Cluster generator에 `argocd.argoproj.io/secret-type: cluster` 같은 selector를 붙였는가.
- **Matrix의 키 충돌이 없는가**: Git generator를 두 개 쓰면 `pathParamPrefix`를 붙였는가. `goTemplate: true`에서는 충돌이 조용히 한쪽 값으로 덮이므로 2.5절의 규칙을 확인한다.
- **갱신 주기를 이해했는가**: Git 변경이 최대 3분(기본) 뒤에 보이는 것을 허용하는가. 더 빨라야 하면 웹훅이나 `requeueAfterSeconds`, 어노테이션 새로고침을 쓴다.
- **배포 순서가 필요한가**: dev, staging, prod 순서와 부분 배포가 필요하면 Progressive Syncs를 켜고 `strategy.type: RollingSync`와 라벨 기반 `steps`를 정의했는가. RollingSync는 Application의 자동 동기화를 강제로 끈다는 점을 기억한다.
- **상태를 모니터링하는가**: `status.conditions`의 `ErrorOccurred`와 `status.health`를 알림 대상으로 삼았는가. ApplicationSet이 Degraded가 되면 Application이 아예 만들어지지 않아 Argo CD Application 화면에는 아무것도 보이지 않는다.
- **권한 경계를 지켰는가**: ApplicationSet 생성 권한은 관리자만인가. `project`를 템플릿으로 만든다면 Git 저장소 커밋 권한과 PR 승인 정책을 통제했는가. AppSet in any namespace를 켰다면 `allowed-scm-providers`와 `token-ref-strict-mode`를 설정했는가.

---

## 7. 자주 하는 오해

| 오해 | 실제 |
| --- | --- |
| ApplicationSet 수준 `syncPolicy.automated`를 켜면 Application이 자동 동기화된다 | ApplicationSet의 CRD 스키마에는 `applicationsSync`와 `preserveResourcesOnDeletion`밖에 없다. 나머지 필드는 잘려 쓸 수 없다. `automated`는 `template.spec.syncPolicy` 아래에 둔다 |
| `applicationsSync: create-only`로 두었으니 ApplicationSet을 지워도 Application이 남는다 | 그 정책은 컨트롤러가 desired 목록에서 빠진 Application을 지우지 않는다는 뜻일 뿐이다. ApplicationSet 삭제 시 ownerReference GC를 막지 못하므로 ApplicationSet에 `resources-finalizer`를 붙이고 background cascading을 써야 한다 |
| `preserveResourcesOnDeletion: true`면 ApplicationSet을 지웠을 때 Application도 남는다 | Application 오브젝트는 ownerReference로 삭제되고, 클러스터의 Deployment·Service 같은 리소스만 남는다. 리소스 finalizer가 Application에 붙지 않게 하는 옵션이다 |
| `kubectl delete applicationset --cascade=orphan`으로 지우면 클러스터 리소스가 안전하다 | Application 오브젝트만 고아가 된다. Application에는 `resources-finalizer`가 그대로 있어서 나중에 Application이나 클러스터 정리를 하면 리소스가 삭제된다 |
| Git에 푸시하면 즉시 Application이 생긴다 | Git generator 기본 requeue는 3분이고 repo-server revision 캐시의 영향도 받는다. refresh 어노테이션, 웹훅, `requeueAfterSeconds`로 줄일 수 있다 |
| Matrix에 Git generator 두 개를 넣으면 알아서 합쳐진다 | `goTemplate: false`에서는 중복 키 에러로 멈추고, `goTemplate: true`에서는 `mergo` 병합으로 한쪽 값이 조용히 이긴다. 두 경우 모두 `pathParamPrefix`가 안전하다 |
| Merge는 첫 번째 generator 값이 항상 이긴다 | Merge는 뒤쪽 generator가 앞쪽을 덮어쓴다(우선순위 bottom-to-top). 첫 번째 generator는 기본값이다 |
| ApplicationSet이 만든 Application은 내가 수정한 대로 유지된다 | 컨트롤러는 이름을 기준으로 매 reconcile마다 desired와 비교해 MergePatch를 보낸다. `preservedFields`와 `ignoreApplicationDifferences`에 적은 예외만 유지된다 |
| Progressive Sync를 켜면 RollingSync 설정만 하면 된다 | 기능 자체가 기본 비활성이고, RollingSync는 template의 자동 동기화를 강제로 끈다. 스텝 정의가 비면 `No steps defined for rollout` 조건이 남는다 |
| 모든 클러스터에 같은 Application이 잘 만들어지니 안전하다 | ApplicationSet이 Degraded면 Application이 아예 안 생기고, 잘못된 이름 템플릿은 기존 Application을 삭제한 뒤 새로 만든다. `status.conditions`를 봐야 한다 |

---

## 8. 참고 문서

- [Argo CD Docs, Introduction to ApplicationSet controller](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/): 컴포넌트 역할, 최소 예제, 처리 순서
- [Argo CD Docs, How ApplicationSet controller interacts with Argo CD](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Argo-CD-Integration/): 컨트롤러 책임 범위
- [Argo CD Docs, Generators](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators/): generator 목록과 개요
- [Argo CD Docs, List Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-List/): 임의 키, `elementsYaml`
- [Argo CD Docs, Cluster Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/): 파라미터, selector, `values`, `flatList`, 노출하지 않는 어노테이션
- [Argo CD Docs, Git Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/): 디렉터리와 파일, `pathParamPrefix`, `exclude`, 폴링, 웹훅
- [Argo CD Docs, Git File Generator Globbing](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git-File-Globbing/): 기본 globbing과 새 globbing 플래그
- [Argo CD Docs, OCI Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-OCI/): OCI 디렉터리와 파일, GHCR 웹훅, 제한
- [Argo CD Docs, Matrix Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Matrix/): 조합, 자식 간 파라미터 보간, 제한 사항
- [Argo CD Docs, Merge Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Merge/): `mergeKeys`, 우선순위, 제한 사항
- [Argo CD Docs, SCM Provider Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-SCM-Provider/): 저장소 검색, 필터, 파라미터
- [Argo CD Docs, Pull Request Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Pull-Request/): provider별 설정, 필터, 파라미터, 웹훅
- [Argo CD Docs, Cluster Decision Resource Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster-Decision-Resource/): duck typing ConfigMap, 결정 목록
- [Argo CD Docs, Plugin Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Plugin/): ConfigMap 설정, 토큰, RPC 형식
- [Argo CD Docs, Post Selector](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Post-Selector/): generator 단위 `selector`
- [Argo CD Docs, Go Template](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/GoTemplate/): 문법, 함수, `missingkey=error`, 마이그레이션
- [Argo CD Docs, Templates](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Template/): 템플릿 필드, generator template, `templatePatch`
- [Argo CD Docs, Controlling if/when the ApplicationSet controller modifies Application resources](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Controlling-Resource-Modification/): `applicationsSync` 정책, `ignoreApplicationDifferences`, `preservedFields`, dry-run
- [Argo CD Docs, Application Pruning and Resource Deletion](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Application-Deletion/): `preserveResourcesOnDeletion`, `--cascade=orphan` 경고
- [Argo CD Docs, Progressive Syncs](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Progressive-Syncs/): RollingSync, `maxUpdate`, `deletionOrder: Reverse`
- [Argo CD Docs, ApplicationSet in any namespace](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Appset-Any-Namespace/): 네임스페이스 허용, SCM provider 제한, `tokenRef` 제한
- [Argo CD Docs, ApplicationSet Security](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Security/): 관리자 권한, 템플릿 `project` 필드
- [Argo CD Docs, ApplicationSet Web UI](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Web-UI/): `status.health` 판정, 템플릿 project와 미리보기 제한
- [Argo CD Docs, Getting Started](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Getting-Started/): 번들 설치, HA 모드
- [Argo CD Docs, argocd-cmd-params-cm.yaml](https://argo-cd.readthedocs.io/en/stable/operator-manual/argocd-cmd-params-cm-yaml/): `applicationsetcontroller.*` 설정 키와 기본값
- [Argo CD CLI, argocd appset create](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_appset_create/): `--dry-run` 포함 명령 옵션
- [Argo CD CLI, argocd appset get](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_appset_get/): 상태 확인 명령
- [Argo CD v3.6.7 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7): 기준 릴리스(2026-12-15)
- [Argo CD source, applicationset_controller.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/controllers/applicationset_controller.go): reconcile 순서, 검증, 정책, status
- [Argo CD source, template.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/controllers/template/template.go): generator 호출과 templatePatch 적용
- [Argo CD source, utils.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/utils/utils.go): `RenderTemplateParams`의 finalizer 추가 조건
- [Argo CD source, createOrUpdate.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/utils/createOrUpdate.go): MergePatch 비교와 `ignoreApplicationDifferences`
- [Argo CD source, policy.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/utils/policy.go): `DefaultPolicy` 우선순위
- [Argo CD source, matrix.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/generators/matrix.go): Matrix 병합과 제한 오류
- [Argo CD source, merge.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/applicationset/generators/merge.go): Merge 우선순위와 중복 키 오류
- [Argo CD source, applicationset_types.go](https://github.com/argoproj/argo-cd/blob/v3.6.7/pkg/apis/application/v1alpha1/applicationset_types.go): 조건, 사유, `CalculateHealth`
- [Argo CD source, applicationset-crd.yaml](https://github.com/argoproj/argo-cd/blob/v3.6.7/manifests/crds/applicationset-crd.yaml): `spec.syncPolicy` 스키마
- [Argo CD source, applicationset_controller command](https://github.com/argoproj/argo-cd/blob/v3.6.7/cmd/argocd-applicationset-controller/commands/applicationset_controller.go): 플래그 기본값과 네임스페이스 검증
- [Kubernetes Docs, Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/): selector 문법
- [Kubernetes Docs, Garbage Collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/): ownerReference와 cascading deletion
- [DevOps 심화, Argo CD와 GitOps 드리프트 감지](https://find-marshmello.tistory.com/307)
- [GitOps, Argo CD ComparisonError·SyncError 트러블슈팅](https://find-marshmello.tistory.com/316)
