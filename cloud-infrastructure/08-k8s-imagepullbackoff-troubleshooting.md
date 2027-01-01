# [K8s 심화] ImagePullBackOff·ErrImagePull 해결: 이미지 태그, 레지스트리 인증, 노드 런타임 점검

배포를 마치고 `kubectl get pods`를 열었더니 새 파드가 `ImagePullBackOff`에 머물러 있습니다. `kubectl describe pod`에는 `Failed to pull image` 이벤트가 몇 줄 찍혀 있고, 이미지 이름과 태그는 직전 배포까지 잘 쓰던 값입니다. 그런데 같은 매니페스트가 어떤 노드에서는 뜨고 어떤 노드에서는 뜨지 않거나, 사내 레지스트리로 옮긴 다음 날부터 모든 새 파드가 같은 상태로 멈춥니다.

`ImagePullBackOff`와 `ErrImagePull`은 원인의 이름이 아니라 kubelet이 실패를 표시하고 재시도를 미루는 상태의 이름입니다. 그래서 상태만 보고 `imagePullSecrets`를 더 붙이거나 노드를 재시작하면, 정작 원인인 태그 오타, 만료된 12시간 토큰, 노드의 CA 신뢰 누락, `/var/lib/containerd`의 디스크 고갈 중 어느 것도 건드리지 못한 채 같은 실패를 반복하기 쉽습니다.

본 아티클에서는 kubelet이 이미지를 가져오는 경로를 따라가며, 이미지 참조와 태그가 풀리는 규칙과 `imagePullPolicy`의 기본값, 백오프 계산 방식, `imagePullSecrets`와 ServiceAccount, kubelet credential provider 플러그인까지의 자격 증명 조회 순서, 레지스트리 인증과 TLS, containerd와 `crictl`로 노드 런타임을 점검하는 방법, 그리고 이벤트 메시지별 조치를 분석합니다.

이 글의 근거는 2027-01-01에 확인한 Kubernetes 공식 문서(Images, Pull an Image from a Private Registry, Configure a kubelet image credential provider, Debug Pods, Kubelet Configuration v1beta1, Feature Gates, 현재 문서 기준 1.38)와 Kubernetes 소스(`pkg/kubelet/images/image_manager.go`, `pkg/kubelet/kuberuntime`, `pkg/kubelet/kubelet.go`, `pkg/kubelet/events/event.go`, `staging/src/k8s.io/client-go/util/flowcontrol/backoff.go`), CRI API 정의(`api.proto`), containerd 공식 문서(CRI config, Registry Configuration), cri-tools `crictl` 문서와 소스, Amazon ECR, Google Artifact Registry, GKE 이미지 풀 트러블슈팅, Azure Container Registry, Docker Hub 공식 문서입니다. 필자가 별도의 클러스터에서 오류를 재현하거나 부하 실험을 돌려 수치를 측정한 것은 아니며, 본문의 명령 출력과 오류 메시지는 형식을 설명하기 위한 예시입니다.

---

## 1. ErrImagePull과 ImagePullBackOff는 같은 실패의 두 단계다

### 1.1 상태 이름보다 이벤트 메시지가 원인을 말한다

파드가 이미지를 가져오지 못하면 kubelet은 컨테이너를 만들지 못한 것으로 기록하고, 해당 컨테이너의 waiting 이유에 오류 값을 넣습니다. 이 값은 Kubernetes 소스에서 정의된 sentinel 오류입니다. 일반적인 pull 실패는 `ErrImagePull`, 백오프 대기 중에는 `ImagePullBackOff`, 로컬 이미지 상태 조회 실패는 `ImageInspectError`, 이미지 참조 파싱 실패는 `InvalidImageName`, `imagePullPolicy: Never`인데 로컬에 이미지가 없으면 `ErrImageNeverPull`입니다. CRI 런타임이 레지스트리 자체에 닿지 못했다고 구분해 주면 `RegistryUnavailable`, 이미지 서명 검증이 실패하면 `SignatureValidationFailed`가 쓰입니다.

`kubectl get pods`의 STATUS 열에 보이는 `ErrImagePull`과 `ImagePullBackOff`는 이 값 중 가장 흔한 두 가지일 뿐입니다. **상태 이름은 "가져오지 못했다"는 사실만 말하고, 왜 못 가져왔는지는 `kubectl describe pod`의 Events에 남는 `Failed to pull image` 메시지가 말합니다.** 실제로 kubelet은 pull이 실패할 때마다 `Failed` 이유의 경고 이벤트에 `Failed to pull image "<이미지>": <런타임 오류>`를 남기고, 이어서 같은 이유로 `Error: ErrImagePull` 또는 `Error: ImagePullBackOff` 이벤트를 기록합니다. 백오프 대기 중에는 `BackOff` 이유의 이벤트로 `Back-off pulling image "<이미지>"`를 남깁니다.

아래는 `kubectl describe pod`의 Events가 보통 어떤 모양인지 정리한 예시입니다. 메시지의 세부 문구는 컨테이너 런타임과 레지스트리에 따라 달라집니다.

```text
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  Normal   Pulling    5m (x2 over 7m)     kubelet            Pulling image "registry.example.com/team/app:1.4.0"
  Warning  Failed     5m (x2 over 7m)     kubelet            Failed to pull image "registry.example.com/team/app:1.4.0": rpc error: code = NotFound desc = failed to pull and unpack image "registry.example.com/team/app:1.4.0": failed to resolve reference "registry.example.com/team/app:1.4.0": registry.example.com/team/app:1.4.0: not found
  Warning  Failed     5m (x2 over 7m)     kubelet            Error: ErrImagePull
  Normal   BackOff    4m58s (x4 over 7m)  kubelet            Back-off pulling image "registry.example.com/team/app:1.4.0"
  Warning  Failed     2m (x20 over 7m)    kubelet            Error: ImagePullBackOff
```

> `ErrImagePull`과 `ImagePullBackOff`는 진단 결과가 아니라 kubelet의 진행 상태입니다. 원인을 말하는 줄은 언제나 `Failed to pull image` 뒤에 붙은 런타임 오류 문자열이므로, 그 줄을 끝까지 읽는 것이 첫 단계입니다.

### 1.2 백오프는 10초에서 시작해 300초에서 멈춘다

`ImagePullBackOff`의 `BackOff`는 kubelet이 같은 이미지를 같은 파드에서 다시 당겨 보지 않고 일정 시간 기다리고 있다는 뜻입니다. Kubernetes 소스의 kubelet 상수에는 이미지 pull 백오프의 시작 간격이 `10초`(`imageBackOffPeriod`), 최대 간격이 `300초`(`MaxImageBackOff`)로 정의되어 있습니다. 계산은 client-go의 `flowcontrol.Backoff`가 맡습니다. 첫 실패에서 항목의 대기 시간이 기본값 10초로 초기화되고, 같은 키로 연속 실패할 때마다 두 배가 되며, 상한 300초에서 잘립니다. 마지막 갱신 이후 `2 x 최대 간격`, 즉 600초가 지나면 항목이 만료되어 다시 10초부터 시작합니다.

| 연속 실패 | 다음 시도까지 대기 | 비고 |
| --- | --- | --- |
| 1회차 | 10초 | 기본값으로 초기화 |
| 2회차 | 20초 | 두 배 |
| 3회차 | 40초 | 두 배 |
| 4회차 | 80초 | 두 배 |
| 5회차 | 160초 | 두 배 |
| 6회차 이후 | 300초 | 상한에서 유지 |

백오프 항목의 키는 `<파드 UID>_<이미지 문자열>`입니다. 이 사실은 현장에서 두 가지로 나타납니다. 같은 파드 안에서 컨테이너만 재시작하거나 매니페스트를 다시 적용해도 파드 UID가 그대로면 백오프가 유지되어, 고친 직후에도 몇 분간 `ImagePullBackOff`가 계속 보일 수 있습니다. 반대로 파드를 지우고 새로 만들면 UID가 바뀌어 새 키가 만들어지므로 즉시 다시 시도합니다. 다만 **원인을 고치지 않은 채 파드만 지우는 것은 대기 시간만 초기화할 뿐**이므로, 이벤트로 원인을 확인한 뒤에 시도하는 편이 낫습니다. 이미지 문자열을 다른 태그로 바꾸면 그것도 새 키가 됩니다.

### 1.3 실패 상태를 구분하는 표

| 상태 | 의미 | 주로 확인하는 곳 |
| --- | --- | --- |
| ErrImagePull | pull 시도가 실패한 직후 | Failed 이벤트의 런타임 오류 |
| ImagePullBackOff | 실패 후 백오프 대기 중 | 직전 Failed 이벤트의 문자열 |
| InvalidImageName | 이미지 참조 파싱 실패 | 매니페스트의 이미지 문자열 |
| ImageInspectError | 로컬 이미지 상태 조회 실패 | 노드 런타임과 `crictl` |
| ErrImageNeverPull | Never 정책인데 로컬에 없음 | `imagePullPolicy`와 노드 캐시 |
| RegistryUnavailable | 레지스트리에 연결하지 못함 | 노드 네트워크와 DNS |
| SignatureValidationFailed | 이미지 서명 검증 실패 | 서명 정책과 이미지 |
| FailedCreatePodSandBox | 샌드박스 이미지 pull 실패 | containerd의 pause 설정 |

마지막 줄이 중요합니다. 파드의 애플리케이션 이미지가 아니라 **파드를 감싸는 샌드박스(pause) 이미지를 당기지 못하면 컨테이너 상태가 아니라 파드 이벤트에 `FailedCreatePodSandBox`가 남습니다.** 이 경우 `kubectl get pod`의 STATUS도 `ImagePullBackOff`가 아니라 `ContainerCreating`이나 `Pending`으로 보일 수 있어서, 파드 이벤트까지 봐야 합니다.

### 1.4 60초 안에 끝내는 첫 진단

아래 네 명령이면 어느 계층의 문제인지 거의 갈립니다.

```bash
# 1) 어느 노드에서, 어떤 상태인지 (NODE 열 확인)
kubectl get pod <pod> -o wide

# 2) 컨테이너 상태와 Events의 Failed to pull 이미지 문자열
kubectl describe pod <pod>

# 3) describe와 같은 내용을 한 줄씩 시간순으로
kubectl get events --field-selector involvedObject.name=<pod> --sort-by=.lastTimestamp

# 4) 파드 스펙에 실제로 들어간 image와 imagePullPolicy
kubectl get pod <pod> -o jsonpath='{range .spec.containers[*]}{.name}{" "}{.image}{" "}{.imagePullPolicy}{"\n"}{end}'
```

여기서 세 가지를 먼저 봅니다. NODE 열로 특정 노드에서만 실패하는지(노드 로컬 문제), `image`와 `imagePullPolicy`가 의도한 값인지(매니페스트 문제), `Failed to pull image` 뒤의 문자열이 레지스트리 응답(401, 403, 404, 429)인지 네트워크(DNS, timeout, x509)인지 로컬(disk)인지입니다. **이 분류만 해도 다음에 볼 절이 정해집니다.**

---

## 2. 이미지 참조와 태그: 매니페스트에서 끝나는 실패

### 2.1 이미지 이름은 어디에 어떻게 풀리는가

Kubernetes 문서는 이미지 이름에 레지스트리 호스트가 없으면 Docker 공개 레지스트리(`docker.io`)로 가정한다고 설명합니다. 태그와 다이제스트를 둘 다 쓰지 않으면 태그는 `latest`로 가정합니다. 이름이 저장소 경로 없이 한 단어(`busybox`)뿐이면 `docker.io/library/busybox`로 풀립니다. 태그는 최대 128자이고 `[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}` 패턴을 따라야 합니다. 다이제스트는 이미지 내용의 해시라서 바뀌지 않지만, 태그는 다른 이미지를 가리키도록 옮길 수 있습니다.

| 매니페스트에 쓴 값 | 실제로 가리키는 대상 |
| --- | --- |
| `busybox` | `docker.io/library/busybox:latest` |
| `busybox:1.36` | `docker.io/library/busybox:1.36` |
| `myorg/app:v1` | `docker.io/myorg/app:v1` |
| `registry.example:5000/app:1.4` | 해당 호스트의 5000 포트, `app` 저장소 |
| `gcr.io/proj/img@sha256:...` | 다이제스트로 고정한 이미지 |
| `img:v1@sha256:...` | 태그는 무시되고 다이제스트만 사용 |

마지막 줄은 Kubernetes 문서가 명시한 규칙입니다. 태그와 다이제스트를 함께 쓰면 **다이제스트만 사용**하므로, 태그만 바꿔 배포해도 실제로는 같은 다이제스트를 계속 당깁니다. 또한 문서는 기본 레지스트리 가정을 컨테이너 런타임 설정에서 바꿀 수 있다고 안내합니다. 폐쇄망에서 미러를 기본으로 쓰는 구성이라면 이 설정이 노드마다 같은지 확인해야 합니다.

### 2.2 imagePullPolicy의 기본값은 이미지 모양이 정한다

`imagePullPolicy`를 생략하면 API 서버가 이미지 모양을 보고 네 가지 규칙으로 값을 채웁니다.

| 조건 | 자동으로 정해지는 정책 |
| --- | --- |
| 다이제스트를 지정 | `IfNotPresent` |
| 태그가 `:latest` | `Always` |
| 태그를 생략 | `Always` |
| `:latest`가 아닌 태그 | `IfNotPresent` |

여기에는 잘 알려지지 않은 함정이 하나 있습니다. 문서에 따르면 **`imagePullPolicy`는 객체를 처음 만들 때 정해지고, 나중에 이미지 태그나 다이제스트를 바꿔도 다시 계산되지 않습니다.** 예를 들어 `:latest`가 아닌 태그로 Deployment를 만들면 정책이 `IfNotPresent`로 박히고, 그 뒤 이미지를 `:latest`로 바꿔도 정책은 `IfNotPresent`로 남습니다. `Always`를 원하면 객체를 만든 뒤 직접 바꿔야 합니다.

`Always`의 동작도 정확히 알아 둘 필요가 있습니다. Kubernetes 문서에 따르면 `Always`는 kubelet이 컨테이너를 시작할 때마다 런타임에 pull을 요청하는 것이고, 레지스트리에 접속해 태그를 다이제스트로 확인한 뒤 로컬에 없는 레이어만 내려받습니다. kubelet 스스로는 로컬 캐시 여부를 확인하지 않고 런타임에 위임합니다. 그래서 `Always`가 `ImagePullBackOff`를 일으키는 경우는 대개 "필요한 레이어가 이미 있는데 못 받는다"가 아니라 "레지스트리 확인 자체가 실패한다"(인증 만료, 레이트 리밋, 네트워크)는 뜻입니다.

`Never`는 kubelet이 pull을 시도하지 않고, 로컬에 이미지가 있어도 `imagePullPolicy`와 자격 증명 검증 정책에 따라 접근이 거부될 수 있습니다. 멀티테넌트 클러스터에서 "노드에 캐시된 이미지를 자격 증명 없이 쓰는 것"을 막는 `AlwaysPullImages` 어드미션 컨트롤러도 함께 알아 두면 좋습니다. 이 컨트롤러는 새 파드의 pull 정책을 `Always`로 바꿔 항상 자격 증명을 요구합니다.

### 2.3 태그 실수와 이미지 아키텍처

태그는 움직일 수 있으므로 실패의 모양도 여러 가지입니다. 레지스트리에 없는 태그를 쓰면 `not found` 또는 `manifest unknown`이 오고, 태그를 지우거나 다른 이미지로 옮기면 노드마다 다른 시점에 다른 결과가 나옵니다. 운영 문서가 `:latest`를 권하지 않는 이유도 여기에 있습니다. 재현 가능한 배포를 원하면 다이제스트를 고정하거나, 옮기지 않는 태그 규칙을 정해야 합니다.

멀티 아키텍처 이미지도 자주 걸립니다. 이미지 태그가 아키텍처별 매니페스트를 묶은 인덱스라면 노드의 CPU 아키텍처에 맞는 매니페스트가 있어야 합니다. 예를 들어 `amd64`만 빌드한 이미지를 `arm64` 노드에 배포하면 pull 단계에서 "이 플랫폼의 매니페스트가 없다"는 오류가 납니다. 매니페스트의 `nodeSelector`나 노드 라벨을 함께 확인합니다.

최근에는 이미지 스키마도 원인이 됩니다. containerd 2.0은 Docker 스키마 1 이미지의 pull을 기본으로 막았습니다. GKE 트러블슈팅 문서에는 이 경우의 오류 문구와 함께 `CONTAINERD_ENABLE_DEPRECATED_PULL_SCHEMA_1_IMAGE=1` 환경 변수가 임시 우회라는 설명이 있습니다. 오래된 CI로 빌드한 이미지가 새 런타임 노드에서만 실패한다면 이 가능성을 봅니다.

### 2.4 InvalidImageName: 파싱 자체가 실패하는 경우

kubelet은 pull 전에 이미지 문자열을 `parsers.ParseImageName`으로 해석합니다. 실패하면 `Failed to apply default image tag "<문자열>"` 경고를 남기고 `InvalidImageName`을 반환합니다. 흔한 원인은 저장소 경로의 대문자, 공백이나 줄바꿈이 섞인 이미지 값, 태그에 허용되지 않는 문자, 형식이 깨진 다이제스트입니다. OCI 분포 스펙과 참조 문법에서 저장소 이름은 소문자여야 하므로 `Team/App:1.0` 같은 값은 파싱 단계에서 걸립니다. 태그에는 대문자를 쓸 수 있지만 저장소 경로에는 쓸 수 없다는 점을 기억하면 좋습니다.

### 2.5 매니페스트 점검 명령

Deployment가 만든 파드는 템플릿을 한 번 복사하므로, 이미지와 정책을 템플릿 기준으로 확인합니다.

```bash
# 템플릿의 이미지와 pull 정책, imagePullSecrets를 한 번에
kubectl get deploy <deploy> -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.image}{" "}{.imagePullPolicy}{"\n"}{end}'
kubectl get deploy <deploy> -o jsonpath='{.spec.template.spec.imagePullSecrets}'

# 파드가 어느 노드 라벨과 아키텍처를 가진지
kubectl get pod <pod> -o wide
kubectl get node <node> -L kubernetes.io/arch
```

`kubectl describe pod`의 `Image:`는 매니페스트에 쓴 값이고 `Image ID:`는 실제로 컨테이너를 만든 이미지의 ID입니다. 둘을 함께 보면 노드가 어느 다이제스트를 잡았는지 확인할 수 있고, `kubectl get pods`의 STATUS가 `Running`이어도 `Image ID`가 기대와 다르면 이전 이미지가 실행 중일 수 있습니다.

---

## 3. 레지스트리 인증: kubelet이 자격 증명을 찾는 순서

### 3.1 Pod에서 레지스트리까지의 호출 경로

kubelet이 이미지를 가져오는 일은 한 함수에서 끝나지 않습니다. `pkg/kubelet/images/image_manager.go`의 `EnsureImageExists`가 시작점이고, 순서는 다음과 같습니다.

```text
Pod 스펙 (image, imagePullSecrets)
  |
  v
kubelet imageManager.EnsureImageExists
  |-- 이미지 이름 정규화 (태그/다이제스트 해석, 태그가 없으면 latest 적용)
  |-- 로컬 확인: 정책이 IfNotPresent 또는 Never이면 CRI ImageStatus 조회
  |-- 자격 증명 조회
  |     Pod의 imagePullSecrets + ServiceAccount의 imagePullSecrets
  |     + 노드 수준 keyring + kubelet credential provider 플러그인
  |-- CRI PullImage(ImageSpec, AuthConfig, PodSandboxConfig)
  |     --> containerd CRI 플러그인 --> 레지스트리 /v2 API
  |-- 성공: Pulled 이벤트 / 실패: Failed 이벤트 기록 후 backOff.Next()
```

kubelet은 조회한 자격 증명 중 **요청한 이미지의 저장소 주소(레지스트리 호스트와 경로)에 맞는 것만** 골라 런타임에 넘깁니다. 소스에서는 이미지 이름을 파싱해 저장소를 구한 뒤 keyring을 `Lookup`하는 구조입니다. 맞는 자격 증명이 하나도 없으면 자격 증명 없이, 즉 익명 요청으로 pull을 시도합니다. 그래서 공개 이미지는 잘 받아지는데 비공개 저장소 이미지만 실패한다면, 노드나 레지스트리가 아니라 **Pod에 붙은 자격 증명이 그 저장소 주소와 맞지 않는 것**을 먼저 의심합니다.

여기서 기억할 점이 하나 더 있습니다. kubelet이 런타임에 넘기는 것은 CRI의 `PullImageRequest`에 들어가는 `AuthConfig`(사용자 이름, 비밀번호, auth 토큰, 서버 주소 등)와 `ImageSpec`(이미지 이름, 주석, 런타임 핸들러)입니다. 즉 **자격 증명 결정은 kubelet이 하고, 실제 레지스트리 통신은 containerd가 합니다.** 그래서 "kubelet이 어떤 자격 증명을 골랐는지"와 "containerd가 레지스트리에 어떻게 접속하는지"를 나누어 봐야 합니다.

### 3.2 imagePullSecrets: Secret 만들기와 붙이기

비공개 레지스트리의 표준 방법은 Pod에 `imagePullSecrets`를 지정하는 것입니다. Kubernetes 문서가 권장하는 방식이며, Secret은 반드시 **Pod와 같은 네임스페이스**에 있어야 하고 타입은 `kubernetes.io/dockerconfigjson`(구형 `kubernetes.io/dockercfg`도 인정)이어야 합니다.

```bash
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=robot \
  --docker-password='<토큰>' \
  --docker-email=ops@example.com

# 이미 있는 ~/.docker/config.json을 그대로 옮길 때
kubectl create secret generic regcred \
  --from-file=.dockerconfigjson=/path/to/config.json \
  --type=kubernetes.io/dockerconfigjson
```

Docker Hub에서 만든 Secret이라면 `--docker-server`에 `https://index.docker.io/v1/`를 씁니다. Pod와 Deployment 템플릿에는 이렇게 붙입니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-app
spec:
  containers:
    - name: app
      image: registry.example.com/team/app:1.4.0
  imagePullSecrets:
    - name: regcred
```

Pod마다 붙이는 대신 **ServiceAccount에 `imagePullSecrets`를 넣으면 그 계정을 쓰는 새 Pod가 자동으로 상속**합니다. 문서에 따르면 이 패치는 목록 전체를 교체하므로 기존 항목이 있으면 함께 적어야 합니다.

```bash
kubectl patch serviceaccount default -p '{"imagePullSecrets": [{"name": "regcred"}]}'
kubectl get pod <pod> -o jsonpath='{.spec.imagePullSecrets[*].name}{"\n"}'
```

Secret 이름이 틀리거나 다른 네임스페이스에 있으면 pull을 시도하기 전에 이벤트로 드러납니다. 문서에 따르면 `kubectl describe pod`에서 `FailedToRetrieveImagePullSecret` 이유의 이벤트와 `Unable to retrieve some image pull secrets (<이름>); attempting to pull the image may not succeed.` 메시지가 보입니다. 이 이벤트가 있으면 레지스트리나 네트워크를 볼 필요 없이 Secret부터 고치면 됩니다.

`config.json`의 자격 증명 해석에는 Kubernetes만의 규칙이 있습니다. Docker는 `auths` 키에 루트 URL만 쓰지만, Kubernetes는 글롭과 경로 접두 일치를 허용합니다. 단 글롭 `*`는 한 서브도메인 구간만 대신하므로 `*.kubernetes.io`는 `kubernetes.io` 자체에는 맞지 않고 `abc.kubernetes.io`에만 맞습니다. 경로 접두가 다르면 별도 항목으로 둘 수 있고, kubelet은 매칭되는 자격 증명을 순서대로 시도합니다.

주의할 점도 문서에 적혀 있습니다. `kubectl create secret docker-registry`는 레지스트리 하나만 담는 Secret을 만들고, 명령행에 비밀번호를 적으면 셸 히스토리에 남을 수 있습니다. 여러 레지스트리를 다룬다면 `~/.docker/config.json` 파일을 통째로 넣는 `--from-file` 방식이 낫습니다.

### 3.3 자격 증명이 여러 개면 순서대로 시도하고 오류를 합쳐 보여 준다

kubelet의 `PullImage` 구현은 찾아낸 자격 증명을 하나씩 돌면서 pull을 시도하고, 성공하면 그 자격 증명을 기록한 뒤 반환합니다. 모두 실패하면 시도별 오류를 하나로 합쳐(`utilerrors.NewAggregate`) 반환합니다. 이 구조 때문에 실제 이벤트 메시지는 오류가 여러 개 이어 붙은 긴 문자열이 될 수 있습니다. 이때는 **마지막 구간이 아니라 첫 번째 오류부터 읽어야** 실제 원인(가장 먼저 시도한 자격 증명의 실패 이유)이 보입니다.

또한 `imagePullSecrets`에 Secret을 여러 개 적거나 `config.json`에 항목이 여러 개면 매칭되는 자격 증명을 전부 시도합니다. 그리고 자격 증명이 하나도 없을 때는 익명 요청이 나갑니다. 같은 이미지가 어떤 파드에서는 되고 어떤 파드에서는 안 된다면, 두 파드의 `imagePullSecrets`와 `serviceAccountName`을 나란히 놓고 비교하는 것이 가장 빠릅니다.

> `FailedToRetrieveImagePullSecret`이 보이면 자격 증명 이전 단계에서 Secret을 찾지 못한 것입니다. 레지스트리, 노드, 네트워크를 보기 전에 Secret의 이름과 네임스페이스, ServiceAccount 상속 여부를 먼저 확인합니다.

### 3.4 노드 단위 인증: kubelet credential provider 플러그인

Pod마다 Secret을 붙이는 방식이 맞지 않는 경우가 있습니다. **정적 파드(static pod)는 스펙에서 다른 API 리소스를 참조할 수 없어 `imagePullSecrets`를 쓸 수 없고**, 클라우드 레지스트리의 단기 토큰은 12시간마다 바뀝니다. 이를 위해 kubelet은 exec 플러그인으로 레지스트리 자격 증명을 동적으로 가져오는 **kubelet 이미지 자격 증명 제공자(credential provider)** 메커니즘을 제공합니다. 1.26에서 Stable이 되었고, 그 이전에 kubelet에 내장돼 있던 ACR, ECR, GCR용 내장 자격 증명 통합은 Kubernetes 1.26부터 제거되었습니다.

설정은 kubelet 플래그 두 개로 합니다. `--image-credential-provider-config`는 플러그인 설정 파일(또는 설정 파일이 든 디렉터리, 현재 문서 기준 사전순 병합)이고, `--image-credential-provider-bin-dir`은 플러그인 실행 파일이 있는 디렉터리입니다.

```yaml
apiVersion: kubelet.config.k8s.io/v1
kind: CredentialProviderConfig
providers:
  - name: ecr-credential-provider
    matchImages:
      - "*.dkr.ecr.*.amazonaws.com"
      - "*.dkr.ecr.*.amazonaws.com.cn"
    defaultCacheDuration: "12h"
    apiVersion: credentialprovider.kubelet.k8s.io/v1
    env:
      - name: AWS_PROFILE
        value: example_profile
```

kubelet은 이미지가 `matchImages` 패턴에 맞는 플러그인만 실행합니다. 패턴은 선택적으로 포트와 경로를 포함할 수 있고, 글롭은 도메인 부분에만 쓸 수 있으며 한 서브도메인 구간만 대신합니다. 해석 결과는 `CredentialProviderResponse`로 돌아오는데, 캐시 키 종류(`Image`, `Registry`, `Global`)와 캐시 기간, 이미지 패턴별 `auth` 맵을 담습니다. 응답에 키가 여러 개면 kubelet은 더 긴 키와 비글롭 키를 먼저 시도하고, 인증에 성공한 첫 자격 증명에서 멈춥니다. 캐시가 있으므로 플러그인이 매 pull마다 실행되지는 않습니다.

최근 버전에는 **서비스 계정 토큰을 이미지 pull에 사용**하는 기능이 추가됐습니다. Kubernetes 1.33에서 도입되어 1.34에 Beta, 기본 활성화(`KubeletServiceAccountTokenForCredentialProviders`)되었고 현재 1.38 문서에서는 기본 활성입니다. 플러그인 설정의 `tokenAttributes`에 `serviceAccountTokenAudience`, `cacheType`(`Token` 또는 `ServiceAccount`), `requireServiceAccount`, 필요하면 서비스 계정 주석 키 목록을 적으면, kubelet이 해당 파드에 바인딩된 서비스 계정 토큰을 플러그인 요청에 함께 넘깁니다. 그러면 노드 공통 자격 증명 대신 **그 워크로드의 런타임 신원으로 레지스트리 토큰을 교환**할 수 있습니다.

```yaml
providers:
  - name: my-registry-credential-provider
    matchImages:
      - "registry.example.com"
    defaultCacheDuration: "5m"
    apiVersion: credentialprovider.kubelet.k8s.io/v1
    tokenAttributes:
      serviceAccountTokenAudience: "registry.example.com"
      cacheType: "Token"
      requireServiceAccount: true
```

문서에는 조건이 하나 붙습니다. `ServiceAccountNodeAudienceRestriction` 기능 게이트가 켜져 있으면 kubelet이 그 audience로 토큰을 요청할 권한이 있어야 플러그인이 호출됩니다. `system:nodes` 그룹에 해당 audience의 `request-serviceaccounts-token-audience` 동사 권한을 RBAC으로 부여해야 한다고 안내합니다. 토큰을 받으려는 플러그인을 붙였는데 호출 자체가 안 된다면 이 권한과 기능 게이트를 먼저 봅니다.

### 3.5 이미 있는 이미지에도 자격 증명을 다시 검증한다

`IfNotPresent` 정책의 오래된 동작에는 구멍이 있었습니다. 한 번 노드에 이미지가 내려받아지면, 다른 팀의 파드가 그 이미지 이름만 알면 자격 증명 없이도 로컬 캐시를 그대로 쓸 수 있었습니다. 이를 보완하는 `KubeletEnsureSecretPulledImages` 기능 게이트가 Kubernetes 1.35에 Beta로 올라왔고 기본 활성화입니다(현재 1.38 문서 기준).

동작은 kubelet 설정 `imagePullCredentialsVerificationPolicy`로 정합니다.

- `NeverVerify`: 기능 게이트를 끈 것과 같습니다. 로컬에 있으면 자격 증명을 확인하지 않습니다.
- `NeverVerifyPreloadedImages`: kubelet 밖에서 노드에 넣은 이미지(사전 적재 이미지)는 확인하지 않고, kubelet이 당긴 기록이 있는 나머지 이미지는 확인합니다. 기본값입니다.
- `NeverVerifyAllowlistedImages`: 위와 같되 `preloadedImagesVerificationAllowlist`에 적은 이미지만 확인을 면제합니다.
- `AlwaysVerify`: 모든 이미지에 대해 자격 증명을 확인합니다.

여기서 운용에 중요한 성질이 나옵니다. 문서에 따르면 **이전에 같은 자격 증명으로 성공했던 pull은 레지스트리에 다시 접속하지 않고 로컬에서 검증**됩니다. 반면 자격 증명을 회전하면 새 자격 증명으로는 기존 이미지 기록이 맞지 않으므로 이미지를 다시 pull해야 합니다. 그리고 기능을 처음 켜거나 이미지 pull 기록 디렉터리를 지우면, 그 시점에 노드에 있던 이미지는 모두 사전 적재 이미지로 간주됩니다.

> 자격 증명을 회전한 직후 `ImagePullBackOff`가 새로 생긴다면 회전한 Secret이나 플러그인 응답이 실제로 pull까지 통과하는지 확인해야 합니다. 이 기능이 켜진 클러스터에서는 기존 캐시 이미지도 새 자격 증명으로 재검증 대상이 됩니다.

### 3.6 클라우드 레지스트리 인증 요약

| 레지스트리 | kubelet이 주로 쓰는 자격 증명 | 메모 |
| --- | --- | --- |
| Amazon ECR | 리전 토큰(약 12시간) 또는 ECR 플러그인 | 토큰 만료를 Secret이 따라가지 못함 |
| Artifact Registry | 노드 VM 서비스 계정, 또는 자격 증명 헬퍼 | 노드 계정에 Reader 역할 필요 |
| Azure Container Registry | 관리 ID, 서비스 주체와 AcrPull 역할 | admin 계정은 기본 비활성 |
| Docker Hub | 익명 또는 Docker ID 인증 | 6시간당 pull 한도 있음 |
| gcr.io(Container Registry) | 서비스 계정, Artifact Registry로 이전 | 2025-03-18 종료 |

각 레지스트리 문서에서 확인한 내용을 정리하면 다음과 같습니다.

- **Amazon ECR**: 리전 토큰(`aws ecr get-login-password`, `GetAuthorizationToken`)은 12시간 동안 그 리전에서 유효하고, 모든 리전에 통하는 글로벌 토큰은 기본 12시간에 조정 가능한 유효 기간을 가집니다. Kubernetes 문서의 credential provider 설정 예시도 `ecr-credential-provider`를 `defaultCacheDuration: "12h"`로 둡니다. 같은 12시간이라도 플러그인은 만료 전에 다시 받지만, 정적 Secret에 넣은 토큰은 12시간 뒤 새 파드에서 인증 실패로 이어질 수 있습니다.
- **Google Artifact Registry**: `gcloud auth configure-docker <호스트 목록>`으로 Docker 자격 증명 헬퍼를 등록해 짧은 수명의 자격 증명을 씁니다. GKE 문서에 따르면 kubelet이 Artifact Registry에서 이미지를 당길 때는 **Workload Identity Federation for GKE를 쓰지 않고 노드 VM의 서비스 계정**을 쓰므로, 노드 서비스 계정에 `roles/artifactregistry.reader`(Artifact Registry Reader)가 있어야 합니다. `imagePullSecrets`를 쓴다면 그 Secret에 연결된 서비스 계정에 같은 권한을 줍니다.
- **Azure Container Registry**: 관리 ID나 서비스 주체에 pull 역할(`AcrPull`, 문서 표기 `acrpull`)을 주는 방식이 권장됩니다. admin 계정은 레지스트리마다 있지만 기본 비활성이며 push와 pull 전체 권한을 가지므로 테스트용으로만 쓰라고 문서는 안내합니다.
- **Docker Hub**: 2027-01-01 확인한 문서 기준으로 인증하지 않은 사용자는 6시간당 IPv4 주소 또는 IPv6 /64 서브넷당 100회, 인증한 Personal 사용자는 6시간당 200회, Pro, Team, Business는 무제한입니다. 멀티 아키텍처 이미지는 아키텍처마다 한 번씩 계산되고, 버전 확인은 한도에 포함되지 않습니다. 같은 IP를 공유하는 여러 사용자는 인증했어도 abuse 제한에 걸릴 수 있다고 문서는 경고합니다.

```bash
# ECR 리전 토큰을 imagePullSecret으로 만들 때 (공식 문서의 docker login 예시와 같은 방식)
kubectl create secret docker-registry ecr-regcred \
  --docker-server=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-northeast-2)"

# Artifact Registry 호스트에 자격 증명 헬퍼 등록
gcloud auth configure-docker asia-northeast1-docker.pkg.dev
```

### 3.7 인증 오류 메시지 읽기

| 메시지 단서 | 의미 | 확인할 것 |
| --- | --- | --- |
| `401 Unauthorized` | 자격 증명 없음, 만료, 형식 오류 | Secret 내용과 만료, SA 상속 |
| `failed to authorize ... 401` | 토큰 발급 단계에서 거부 | 레지스트리 계정과 토큰 수명 |
| `403 Forbidden` | 인증은 됐으나 권한 없음 | 저장소 정책과 역할 부여 |
| `pull access denied` | 접근 거부 | 이름 오타, 비공개 저장소 권한 |
| `insufficient_scope` | 토큰 권한 범위 부족 | 토큰 재발급과 scope |
| `denied: requested access ... denied` | 레지스트리의 접근 거부 | 계정, 조직, 저장소 권한 |
| `FailedToRetrieveImagePullSecret` | Secret을 찾지 못함 | 이름과 네임스페이스 |

위 문자열은 레지스트리나 런타임이 실제로 내려 주는 메시지의 대표적인 예시이고, 같은 원인도 레지스트리마다 문구가 다릅니다. 중요한 구분은 **401은 "누구인지 모르겠다", 403은 "누군지는 알지만 지금 요청한 저장소를 볼 권한이 없다"**는 점입니다. GKE 문서도 401에는 노드 서비스 계정의 비활성 여부와 접근 범위를, 403에는 저장소 읽기 역할을 확인하라고 나눠 안내합니다.

---

## 4. 네트워크와 TLS: 노드에서 레지스트리까지의 경로

### 4.1 노드에서 직접 당겨 보면 계층이 갈린다

`Failed to pull image` 문자열이 인증이 아닌 다른 계층을 가리킬 때는, 실제 pull을 수행하는 주체인 노드에서 직접 시도해 보는 것이 가장 빠릅니다. 노드에서 쓰는 도구는 `crictl`입니다. 다만 **`crictl pull`은 kubelet의 `imagePullSecrets`를 쓰지 않습니다.** 노드에 설정된 자격 증명이나 `--creds` 옵션만 사용합니다. 이 성질을 진단에 이용하면 두 경우로 나눌 수 있습니다.

- `crictl pull`은 성공하는데 파드는 실패한다면: 레지스트리, 네트워크, TLS는 정상이고 **Pod에 자격 증명이 전달되는 경로**(`imagePullSecrets`, ServiceAccount, credential provider)가 문제입니다. 3장을 봅니다.
- `crictl pull`도 같은 오류로 실패한다면: 노드에서 레지스트리까지의 **네트워크, TLS, 레지스트리 자체, 또는 노드 디스크** 문제입니다. 이 경우 인증이면 `--creds`로 실제 계정을 넣어 확인합니다.

```bash
# 노드에서 실행 (SSH 또는 kubectl debug node/<node>)
crictl pull registry.example.com/team/app:1.4.0
crictl pull --creds 'robot:<토큰>' registry.example.com/team/app:1.4.0

# 레지스트리 호스트 도달성과 DNS를 따로 본다
getent hosts registry.example.com
curl -sS -o /dev/null -w '%{http_code}\n' https://registry.example.com/v2/
```

`curl`로 `/v2/`를 치면 레지스트리가 살아 있는지와 401(인증 필요), 200(공개 또는 인증 통과) 같은 응답을 빠르게 볼 수 있습니다. 여기서 DNS 응답이 없거나 TLS 핸드셰이크가 실패하면 kubelet 로그를 뒤질 필요 없이 4.2절의 원인입니다.

### 4.2 메시지 단서로 계층 나누기

| 메시지 단서 | 의심 계층 | 대개 확인할 것 |
| --- | --- | --- |
| `lookup <host> ... no such host` | DNS | 노드의 resolv.conf, 사설 DNS |
| `server misbehaving` | DNS | 업스트림 DNS와 노드 방화벽 |
| `i/o timeout` | 네트워크 | 노드 egress 443, 프록시, 방화벽 |
| `connection refused` | 네트워크 | 포트, 레지스트리 프로세스 상태 |
| `x509: certificate signed by unknown authority` | TLS | 노드와 런타임의 CA 신뢰 |
| `x509: certificate is valid for ...` | TLS | 호스트 이름과 인증서 SAN |
| `x509: certificate has expired` | TLS | 인증서 갱신 시각 |
| `not found`, `manifest unknown` | 레지스트리 | 태그, 이름, 아키텍처 |
| `toomanyrequests` | 레이트 리밋 | Docker Hub 한도와 인증 여부 |
| `no space left on device` | 노드 디스크 | 이미지 저장소와 inode |
| `context canceled` | 중단 | 파드 삭제, 노드 재시작, 진행 타임아웃 |

GKE 트러블슈팅 문서도 같은 계층으로 오류 메시지를 묶어 안내합니다. 인증(401, 403), 네트워크 연결(DNS, 방화벽, 인터넷 연결), 이미지 없음(not found), 이미지 타임아웃(`context canceled`), 스키마 비호환으로 나뉩니다. 메시지의 접두는 보통 `Failed to pull image "<이미지>": rpc error: code = <코드> desc = failed to pull and unpack image ... failed to resolve reference ...` 꼴로 반복되므로, 그 뒤에 오는 실제 이유만 뽑아 읽으면 됩니다.

### 4.3 TLS 신뢰: hosts.toml과 노드 CA

사내 레지스트리를 사설 CA로 운영하면 노드마다 그 CA를 신뢰하게 해야 합니다. containerd 2.x의 설정은 `version = 3`에 플러그인 식별자가 `io.containerd.cri.v1.images`로 바뀌었습니다. 레지스트리 설정 디렉터리는 이렇게 지정합니다.

```toml
# containerd 2.x (version = 3)
version = 3
[plugins.'io.containerd.cri.v1.images'.registry]
  config_path = "/etc/containerd/certs.d"
```

```toml
# containerd 1.x (version = 2)
version = 2
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
```

`config_path` 아래에 레지스트리 호스트 이름(포트가 있으면 함께)의 디렉터리를 만들고 `hosts.toml`을 둡니다.

```toml
# /etc/containerd/certs.d/registry.internal:5000/hosts.toml
server = "https://registry.internal:5000"

[host."https://registry.internal:5000"]
  capabilities = ["pull", "resolve"]
  ca = "/etc/containerd/certs.d/registry.internal:5000/ca.crt"
```

공식 문서에 따르면 이 디렉터리의 변경은 containerd 데몬 재시작 없이 반영됩니다. 디렉터리 이름은 호스트 네임스페이스이고, 리눅스에서는 콜론을 포함한 `registry.internal:5000`이 그대로 동작하며 `_default` 디렉터리를 모든 레지스트리의 폴백으로 쓸 수 있습니다. 미러를 둘 때는 `capabilities`를 구분합니다. 공개 미러는 `["pull"]`만, 신뢰하는 사설 미러는 `["pull", "resolve"]`를 줍니다. resolve는 태그를 다이제스트로 확정하는 신뢰 연산이라 공개 미러에 주면 안 된다고 문서는 설명합니다.

테스트용으로 `skip_verify = true`를 쓰는 예가 문서에 있지만, 이는 해당 호스트의 인증서 검증을 끄는 것이므로 운영에는 쓰지 않습니다. 대신 `ca`에 사내 CA 파일을 지정하거나, 노드 OS 신뢰 저장소에 CA를 넣습니다(Debian, Ubuntu 계열은 `/usr/local/share/ca-certificates/`에 복사 후 `update-ca-certificates`, RHEL 계열은 `update-ca-trust`). 노드 전체가 아니라 특정 레지스트리에만 적용하려면 `hosts.toml`의 `ca`가 더 좁은 범위입니다.

자주 놓치는 차이가 하나 있습니다. 예전 containerd 1.4 시절의 `registry.mirrors`, `registry.configs`, `registry.auths` 설정은 deprecated이고, 문서는 `config_path`와 이 예전 항목을 **동시에 지정하면 오류**라고 적고 있습니다. containerd 2.1은 예전 항목이 남아 있으면 자동으로 로컬 pull 모드로 폴백하고 경고를 남기며, 전송 서비스(Transfer Service) 경로에서는 ConfigPath와 Headers만 지원합니다. `hosts.toml`을 고쳤는데 반영이 안 된다면 `containerd config dump`로 어느 플러그인에 어떤 값이 들어갔는지 확인해야 합니다.


### 4.4 pull 타임아웃과 동시성

pull은 기다리는 일이므로 타임아웃과 동시성 설정이 실패의 모양을 바꿉니다.

containerd 2.x CRI 이미지 설정의 기본값은 다음과 같습니다.

- `max_concurrent_downloads = 3`: 한 pull 안에서 레이어를 동시에 내려받는 개수입니다.
- `image_pull_progress_timeout = '5m0s'`: pull 진행이 이 시간 동안 없으면 실패로 정리합니다.
- `use_local_image_pull = false`: 2.1부터 기본은 전송 서비스(Transfer Service) 경로입니다.

kubelet 쪽 설정의 기본값은 이렇습니다.

- `serializeImagePulls` 기본 `true`: 노드가 한 번에 이미지 하나씩만 당깁니다. 서로 다른 파드의 이미지도 직렬화됩니다. 직렬 pull에서는 한 이미지의 pull이 길어지면 뒤의 파드들도 큐에서 기다립니다.
- `maxParallelImagePulls`: `serializeImagePulls`를 `false`로 두었을 때 동시 pull 개수를 제한합니다. Kubernetes 1.35에서 Stable이 되었고, 2 이상으로 두려면 `serializeImagePulls`를 반드시 `false`로 해야 합니다.
- `registryPullQPS` 기본 5, `registryBurst` 기본 10: kubelet이 레지스트리 요청을 초당 몇 건으로 제한할지 정합니다. 0이면 제한이 없습니다.

노드가 새로 추가되어 이미지 캐시가 빈 상태에서 큰 이미지를 쓰는 파드 수십 개가 한꺼번에 뜨면, 직렬 pull과 레이어 동시 다운로드 3이라는 조합 때문에 첫 파드들이 오래 `ContainerCreating`이나 `ImagePullBackOff`로 보일 수 있습니다. 이때 `context canceled`나 타임아웃 계열 오류가 함께 보이면 레지스트리 장애로 단정하지 말고, 노드의 pull 진행 상황과 디스크 쓰기 속도부터 봅니다.

### 4.5 프록시, 폐쇄망, 미러

노드가 외부 인터넷 없이 내부 레지스트리만 볼 수 있는 망이라면, 앞 절의 모든 확인은 노드에서 시작해야 합니다. 노드에 프록시가 필요하면 containerd 데몬 환경에 `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`를 넣어야 하며, 이는 kubelet이 아니라 containerd가 레지스트리에 접속하기 때문입니다. `NO_PROXY`에 내부 레지스트리 호스트를 빼지 않으면 프록시를 거치면서 TLS 호스트 이름이나 응답이 달라져 실패할 수 있습니다. 클라우드 레지스트리도 사설 엔드포인트나 전용 연결 같은 옵션이 있으므로, 노드가 그 경로로 나가는지 방화벽 정책과 라우팅을 확인합니다.

미러나 캐시 레지스트리를 두는 구성은 Docker Hub 한도와 외부 장애를 함께 줄여 줍니다. containerd에서는 `hosts.toml`에 미러 호스트를 먼저 적고 `capabilities = ["pull"]`을 주는 방식입니다. 업스트림은 `server`로 남겨 두면 미러가 실패했을 때 업스트림을 시도합니다. 미러를 `server` 자리에 적으면 업스트림을 아예 쓰지 않습니다.

---

## 5. 노드 런타임 점검: containerd, 샌드박스 이미지, 디스크

### 5.1 kubelet 로그와 crictl

이벤트 메시지가 노드 쪽 문제를 가리키면 노드에서 kubelet과 containerd 로그를 봅니다. kubelet 로그에는 이미지 실패의 원인이 런타임 오류와 함께 남고, containerd 로그에는 레지스트리 요청과 스냅샷 언팩 실패가 남습니다.

```bash
journalctl -u kubelet -n 300 --no-pager | grep -i -E "pull|image|Failed"
journalctl -u containerd -n 300 --no-pager
```

`crictl`은 CRI를 직접 호출하는 CLI입니다. 기본 설정 파일은 `/etc/crictl.yaml`이고, 없으면 `--runtime-endpoint`(짧게 `-r`)로 지정합니다. containerd를 쓰는 노드라면 보통 `unix:///run/containerd/containerd.sock`입니다. 연결 타임아웃 기본값은 2초이므로 응답이 느린 노드에서는 `--timeout`을 늘려 봅니다.

```yaml
# /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
```

| 명령 | 쓰임 |
| --- | --- |
| `crictl pull <이미지>` | 노드에서 직접 pull (kubelet 자격 증명 미사용) |
| `crictl images` | 노드에 있는 이미지와 태그, 크기 |
| `crictl inspecti <이미지>` | 이미지 상세 (ID, 태그, 다이제스트) |
| `crictl ps -a` | 컨테이너 상태 (Exited, Created 포함) |
| `crictl logs <컨테이너>` | 컨테이너 로그 |
| `crictl info` | 런타임 설정과 상태 요약 |
| `crictl rmi --prune` | 미사용 이미지 정리 (pinned는 유지) |
| `ctr -n k8s.io images ls` | containerd 네임스페이스 k8s.io의 이미지 |

`crictl rmi --prune`은 소스에서 pinned 이미지를 제외하도록 되어 있지만, 운영 노드에서 무심코 돌리면 다음 배포에서 다시 pull해야 할 이미지를 지우게 됩니다. 디스크가 급하지 않다면 kubelet의 이미지 GC 임계값을 먼저 조정합니다. 노드에 셸이 없으면 `kubectl debug node/<노드>`로 호스트 파일 시스템이 `/host`에 마운트된 디버그 파드를 띄울 수 있습니다.

### 5.2 샌드박스(pause) 이미지 실패는 ImagePullBackOff가 아니다

모든 파드는 애플리케이션 컨테이너를 만들기 전에 파드 샌드박스를 만듭니다. 이 샌드박스의 이미지가 흔히 말하는 pause 이미지이고, 이것을 당기지 못하면 kubelet은 컨테이너 시작 이전 단계에서 실패하므로 `FailedCreatePodSandBox` 이유의 파드 이벤트를 남깁니다. `kubectl describe pod`의 Events에 `Failed to create pod sandbox`가 보이고, 그 안에 어느 샌드박스 이미지를 당기지 못했는지가 함께 나옵니다.

이 이미지는 Pod 스펙이 아니라 **컨테이너 런타임 설정**이 정합니다. containerd 2.x의 기본 설정에는 이렇게 들어 있습니다.

```toml
[plugins.'io.containerd.cri.v1.images'.pinned_images]
  sandbox = 'registry.k8s.io/pause:3.10.2'
```

containerd 1.x 설정에서는 `sandbox_image = "registry.k8s.io/pause:3.10.2"`가 같은 역할입니다. 현재 kubelet 플래그 문서에는 이 값을 바꾸는 `--pod-infra-container-image` 플래그가 없으므로, 샌드박스 이미지를 바꾸려면 런타임 설정을 고쳐야 합니다. 폐쇄망에서 `registry.k8s.io`에 닿지 못해 모든 파드가 `ContainerCreating`에서 멈춘다면, 십중팔구 이 설정을 사내 미러의 pause 이미지로 바꾸지 않은 경우입니다. 샌드박스 이미지도 일반 이미지와 같은 레지스트리 설정과 hosts.toml을 따릅니다.

### 5.3 디스크: no space left on device와 이미지 GC

이미지 pull은 레지스트리에서 받은 레이어를 노드 디스크에 쓰고 스냅샷으로 푸는 과정입니다. 디스크나 inode가 부족하면 다운로드 도중 `no space left on device`로 실패합니다. 확인은 노드에서 합니다.

```bash
df -h /var/lib/containerd
df -i /var/lib/containerd
kubectl describe node <노드> | grep -A6 Conditions
kubectl describe node <노드> | grep -A8 -E "Capacity|Allocatable"
```

kubelet은 이미지 디스크 사용률과 여유 공간으로 이미지 GC와 노드 압박 퇴거를 판단합니다. KubeletConfiguration 문서 기준 기본값은 다음과 같습니다.

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `imageGCHighThresholdPercent` | 85 | 이 사용률을 넘으면 이미지 GC 실행 |
| `imageGCLowThresholdPercent` | 80 | 이 사용률까지 정리 |
| `imageMinimumGCAge` | 2m | 미사용 이미지의 최소 나이 |
| `imageMaximumGCAge` | 0s | 비활성 (나이만으로 GC 안 함) |
| `evictionHard nodefs.available` | 10% | 노드 fs 여유 부족 시 퇴거 |
| `evictionHard nodefs.inodesFree` | 5% | 노드 fs inode 부족 시 퇴거 |
| `evictionHard imagefs.available` | 15% | 이미지 fs 여유 부족 시 퇴거 |

노드의 `DiskPressure` 컨디션이 True이면 스케줄링과 퇴거가 함께 일어나서, 증상이 이미지 pull 실패와 파드 퇴거로 섞여 보입니다. `df -h`로 공간이 남아 보이는데도 실패한다면 `df -i`로 inode를, 그리고 `journalctl -u containerd`에서 언팩 실패를 확인합니다.

### 5.4 런타임 상태 한 번에 보기

레지스트리 설정, 샌드박스 이미지, pull 타임아웃이 실제로 어떤 값으로 적용됐는지는 다음 명령으로 한 번에 확인합니다.

```bash
systemctl status containerd --no-pager
containerd config dump | grep -n -E "registry|config_path|sandbox|image_pull_progress_timeout|max_concurrent_downloads"
crictl info
crictl images | head -20
cat /etc/crictl.yaml
```

`containerd config dump`는 적용 중인 설정과 기본값을 함께 보여 주므로, 4.3절의 설정 파일 경로나 플러그인 식별자를 잘못 적어 "적었다고 생각한 설정이 실제로는 기본값으로 돌아가는" 상황을 잡아 줍니다. 설정 파일을 고쳤다면 `hosts.toml` 디렉터리처럼 재시작이 필요 없는 항목을 제외하고는 containerd 데몬 재시작이 필요한지 문서로 확인합니다. 운영 클러스터에서는 런타임 재시작을 진단의 마지막 수단으로 두고, 같은 이미지가 다른 노드에서는 되는지부터 비교합니다.

### 5.5 노드에서 자주 놓치는 런타임 원인

- 노드 간 설정 불일치: 노드 풀을 교체하거나 수동으로 노드를 추가하면서 `config_path`나 CA, 샌드박스 이미지가 다른 노드가 한 대 섞입니다. 같은 파드가 특정 노드에서만 실패하면 그 노드의 `containerd config dump`를 기준 노드와 비교합니다.
- 런타임 소켓 문제: kubelet이 런타임에 연결하지 못하면 이미지 이전에 컨테이너 생성 자체가 실패합니다. `crictl info`가 응답하지 않으면 CNI나 이미지보다 런타임 프로세스와 소켓을 봅니다.
- 레지스트리 자체 장애: 노드 여러 대에서 같은 시각에 같은 오류가 나면 노드가 아니라 레지스트리나 그 앞단 프록시입니다. `curl`로 `/v2/` 응답을 확인하고 레지스트리 로그를 봅니다.
- 큰 이미지와 느린 네트워크: 이미지 크기를 줄이거나 레이어 수를 줄이는 것이 근본이고, 그 전에는 `serializeImagePulls`, `maxParallelImagePulls`, 런타임의 동시 다운로드 설정을 검토합니다.

---

## 6. 진단 순서와 재발 방지 체크리스트

### 6.1 이벤트 메시지에서 조치까지

| 이벤트 메시지 단서 | 의심 원인 | 먼저 볼 절 |
| --- | --- | --- |
| `not found`, `manifest unknown` | 태그, 이름, 삭제, 아키텍처 | 2.1, 2.3 |
| `InvalidImageName` | 이미지 문자열 문법 | 2.4 |
| `401`, `403`, `pull access denied` | 자격 증명과 권한 | 3.2, 3.7 |
| `FailedToRetrieveImagePullSecret` | Secret 이름과 네임스페이스 | 3.2 |
| `x509`, `tls` | 노드 CA와 인증서 | 4.3 |
| `lookup`, `i/o timeout`, `refused` | DNS, egress, 프록시 | 4.1, 4.2 |
| `no space left on device` | 노드 디스크와 inode | 5.3 |
| `FailedCreatePodSandBox` | pause 이미지와 미러 | 5.2 |
| `context canceled`, 타임아웃 | 대형 이미지, 동시성, 중단 | 4.4 |

실제 순서는 이렇게 잡습니다. 먼저 `kubectl get pod -o wide`로 노드와 상태를 보고, `kubectl describe pod`의 `Failed to pull image` 줄에서 위 표의 단서를 찾습니다. 매니페스트(이미지, 태그, 정책, 자격 증명 이름) 문제라면 클러스터를 건드리지 않고 고칩니다. 노드 문제라면 해당 노드에서 `crictl pull`로 계층을 가르고, 인증이면 `--creds`로, 네트워크면 `curl`과 `getent`로 확인합니다. 고친 뒤에는 백오프가 남아 있을 수 있으므로 파드를 새로 만들어 즉시 다시 시도합니다.

### 6.2 재발 방지 체크리스트

- 이미지는 다이제스트 또는 옮기지 않는 태그로 고정하고, 운영에 `:latest`를 쓰지 않습니다.
- `imagePullSecrets`는 Pod마다 반복하지 말고 ServiceAccount에 붙이거나, 클라우드는 credential provider 플러그인으로 단기 자격 증명을 받습니다.
- ECR처럼 만료되는 토큰을 정적 Secret으로 오래 쓰지 않습니다. 갱신 주기와 만료 시각을 함께 관리합니다.
- 정적 파드와 시스템 컴포넌트는 Secret을 참조할 수 없으므로 노드 자격 증명이나 사전 적재 이미지로 해결합니다.
- `imagePullPolicy`는 객체 생성 후 자동으로 바뀌지 않으므로, 이미지를 바꿀 때 정책도 함께 확인합니다.
- 사내 레지스트리 CA와 pause 이미지를 노드 프로비저닝 템플릿에 넣고, 노드가 늘어도 같은 설정이 되게 합니다.
- 멀티테넌트 클러스터라면 `AlwaysPullImages` 또는 `KubeletEnsureSecretPulledImages` 정책으로 캐시 이미지의 자격 증명 검증 범위를 정합니다.
- 노드의 이미지 파일 시스템 여유 공간과 inode, `DiskPressure`를 모니터링하고 경보를 겁니다.
- Docker Hub는 인증 pull을 쓰거나 미러를 두고, 한도에 걸렸을 때의 대응 절차를 정해 둡니다.
- 큰 이미지와 대량 동시 배포가 예정된 노드 풀은 pull 동시성, 레지스트리 QPS, 런타임 타임아웃을 미리 점검합니다.

### 6.3 검증 범위

이 글은 2027-01-01에 확인한 Kubernetes 1.38 공식 문서, Kubernetes·CRI·containerd·cri-tools 소스와 문서, Amazon ECR, Google Artifact Registry, GKE, Azure Container Registry, Docker Hub 공식 문서를 근거로 작성했습니다. 필자가 별도의 클러스터를 띄워 각 오류를 재현하거나 부하, 시간, 비용을 측정한 수치는 없습니다. 본문의 이벤트 출력, 명령 결과, 오류 메시지는 문서와 소스에 나타난 형식을 설명하기 위한 예시이며, 실제 문구는 런타임 버전과 레지스트리에 따라 달라질 수 있습니다.

---

## 7. 참고 문서

- [Kubernetes, Images](https://kubernetes.io/docs/concepts/containers/images/): 이미지 이름, 태그, 다이제스트, 기본 pull 정책, ImagePullBackOff, 직렬·병렬 pull, credential provider, KubeletEnsureSecretPulledImages
- [Kubernetes, Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/): docker-registry Secret, Pod imagePullSecrets, FailedToRetrieveImagePullSecret, 다중 레지스트리
- [Kubernetes, Configure a kubelet image credential provider](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-credential-provider/): CredentialProviderConfig, matchImages, tokenAttributes, 서비스 계정 토큰
- [Kubernetes, Service Accounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/): ServiceAccount에 imagePullSecrets 붙이기
- [Kubernetes, Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/): Waiting 상태와 이미지 pull 실패
- [Kubernetes, Kubelet CredentialProvider v1](https://kubernetes.io/docs/reference/config-api/kubelet-credentialprovider.v1/): CredentialProviderRequest와 Response, PluginCacheKeyType
- [Kubernetes, Kubelet Configuration v1beta1](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/): imagePullCredentialsVerificationPolicy, serializeImagePulls, maxParallelImagePulls, registryPullQPS, image GC, evictionHard
- [Kubernetes, kubelet Command Line](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/): image-credential-provider-config, image-credential-provider-bin-dir, feature gates
- [Kubernetes, Feature Gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/): KubeletEnsureSecretPulledImages, KubeletServiceAccountTokenForCredentialProviders, RuntimeClassInImageCriApi
- [Kubernetes, Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/): AlwaysPullImages
- [Kubernetes, kubectl create secret docker-registry](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_secret_docker-registry/)
- [Kubernetes, Container Runtime Interface](https://kubernetes.io/docs/concepts/containers/cri/)
- [Kubernetes 소스, image_manager.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/images/image_manager.go): EnsureImageExists, evalCRIPullErr, 백오프 키, 자격 증명 조회
- [Kubernetes 소스, kuberuntime_image.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kuberuntime/kuberuntime_image.go): 자격 증명 순차 시도와 오류 합치기
- [Kubernetes 소스, kuberuntime_container.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kuberuntime/kuberuntime_container.go): startContainer와 이미지 pull 실패 이벤트
- [Kubernetes 소스, kuberuntime_manager.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kuberuntime/kuberuntime_manager.go): FailedCreatePodSandBox 이벤트
- [Kubernetes 소스, kubelet.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/kubelet.go): imageBackOffPeriod 10초, MaxImageBackOff 300초
- [Kubernetes 소스, events/event.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/events/event.go): Pulling, Pulled, Failed, BackOff, InspectFailed, ErrImageNeverPull
- [Kubernetes 소스, flowcontrol/backoff.go](https://github.com/kubernetes/kubernetes/blob/master/staging/src/k8s.io/client-go/util/flowcontrol/backoff.go): 지수 백오프와 만료
- [Kubernetes 소스, parsers/parsers.go](https://github.com/kubernetes/kubernetes/blob/master/pkg/util/parsers/parsers.go): 이미지 이름 파싱과 기본 latest
- [CRI API 정의, api.proto](https://github.com/kubernetes/cri-api/blob/master/pkg/apis/runtime/v1/api.proto): ImageSpec, AuthConfig, PullImageRequest, Image
- [containerd, CRI plugin configuration](https://github.com/containerd/containerd/blob/main/docs/cri/config.md): registry config_path, pinned_images.sandbox, image_pull_progress_timeout, Transfer Service
- [containerd, Registry Configuration](https://github.com/containerd/containerd/blob/main/docs/hosts.md): hosts.toml, capabilities, ca, skip_verify, 레지스트리 네임스페이스
- [cri-tools, crictl 문서](https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md): pull, images, inspecti, rmi --prune, /etc/crictl.yaml
- [Amazon ECR, Private registry authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html): 리전 토큰 12시간, 글로벌 토큰, get-login-password
- [Google Artifact Registry, Docker authentication](https://cloud.google.com/artifact-registry/docs/docker/authentication): gcloud credential helper, configure-docker
- [GKE, Troubleshoot image pulls](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/image-pulls): 오류 메시지별 원인, 401과 403, 노드 서비스 계정, schema 1
- [GKE, Configure node service accounts](https://docs.cloud.google.com/kubernetes-engine/security/configure-node-service-accounts): roles/artifactregistry.reader, 노드 서비스 계정
- [Azure Container Registry, Authentication](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication): 관리 ID, 서비스 주체, admin 기본 비활성
- [Azure Container Registry, Authenticate from Kubernetes](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-auth-kubernetes): AcrPull, imagePullSecrets
- [Docker Hub, Pull usage and limits](https://docs.docker.com/docker-hub/usage/pulls/): 익명 100회, Personal 200회, 6시간 기준
- [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md): v2 API와 태그 형식
- [K8s 심화, Graceful Shutdown과 preStop 훅](https://find-marshmello.tistory.com/306)
- [K8s 심화, 파드 OOMKilled(exit code 137)와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)
- [보안 심화, Spring Boot Actuator 노출 점검](https://find-marshmello.tistory.com/315)
- [플랫폼 1편, 컨테이너 격리의 실체](https://find-marshmello.tistory.com/281)
