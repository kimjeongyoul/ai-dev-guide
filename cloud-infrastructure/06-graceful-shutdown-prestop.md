# [K8s 심화] Graceful Shutdown과 preStop 훅 — 롤링 배포 중 502 에러를 막는 설정

롤링 배포를 돌리면 대시보드에는 "성공"이 뜨는데, 그 몇 초 사이에 사용자 클라이언트에는 502 Bad Gateway가 간헐적으로 찍힙니다. 파드는 정상이고 새 버전도 정상인데, 이전 버전 파드가 사라지는 그 찰나에만 에러가 납니다. `terminationGracePeriodSeconds`를 늘려도, `preStop`에 `sleep`을 넣어도 같은 증상이 반복되는 경우가 많습니다.

많은 글이 "preStop에 sleep 10초를 넣으세요"에서 멈춥니다. 하지만 왜 10초인지, 그 10초 동안 Kubernetes와 kube-proxy와 앞단 로드밸런서가 각각 무엇을 하고 있는지, 그리고 그 시간을 `terminationGracePeriodSeconds`와 애플리케이션 종료 타임아웃 안에 어떻게 배분해야 하는지는 거의 설명하지 않습니다. 설정만 복사하면 부하가 올라가는 순간 다시 502가 납니다.

본 아티클에서는 Pod가 삭제될 때 kubelet과 컨트롤 플레인이 정확히 어떤 순서로 움직이는지, `EndpointSlice`의 `terminating`·`serving` 조건과 kube-proxy 전파 지연이 502를 만드는 경로, `preStop` 훅과 `terminationGracePeriodSeconds`의 시간 예산 계산, Spring Boot와 Nginx에서의 실제 설정, 그리고 그래도 남는 502를 추적하는 체크리스트를 분석합니다.

이 글의 근거는 2026-12-31에 확인한 Kubernetes 공식 문서(현재 문서 기준 1.38), Spring Boot 4.2.1 레퍼런스와 애플리케이션 프로퍼티 문서, AWS Elastic Load Balancing 문서, 공식 nginx 컨테이너 이미지의 Dockerfile입니다. 필자가 별도의 부하 테스트를 돌려 수치를 측정한 것은 아니며, 본문의 타임라인과 설정값은 문서에 적힌 메커니즘을 기준으로 한 설명용 예시입니다.

---

## 1. 롤링 배포 중 502가 생기는 순간 — 두 개의 타임라인

### 1.1 Pod 종료는 하나의 이벤트가 아니라 여러 컴포넌트의 경쟁이다

`kubectl rollout restart`나 새 이미지를 배포하면 Deployment 컨트롤러는 새 ReplicaSet을 만들고, 새 Pod가 준비되면 이전 Pod에 삭제를 요청합니다. 이때 Pod 하나가 사라지는 과정은 Kubernetes 공식 문서의 "Pod Termination Flow"가 다음 순서로 설명합니다.

1. Pod 삭제 요청이 들어오면 API 서버는 Pod에 **deletionTimestamp**와 유예 기간(기본 30초)을 기록합니다. `kubectl describe`에서 이 상태가 `Terminating`으로 보입니다.
2. 같은 시점에 노드의 **kubelet**이 종료를 시작합니다. Pod에 `preStop` 훅이 정의되어 있고 `terminationGracePeriodSeconds`가 0이 아니면, kubelet은 컨테이너 안에서 그 훅을 실행합니다.
3. `preStop` 훅이 끝나야 kubelet은 컨테이너 런타임에 **TERM(SIGTERM)** 신호를 보냅니다. 컨테이너 런타임은 이미지의 `STOPSIGNAL`을 따르고, 정의돼 있지 않으면 SIGTERM을 씁니다. 사이드카가 없는 한 각 컨테이너에 신호가 도달하는 순서는 보장되지 않습니다.
4. 유예 기간이 만료될 때까지 살아남은 프로세스에는 **SIGKILL**이 갑니다. kubelet은 Pod를 `Failed` 또는 `Succeeded` 단계로 옮기고 API 서버에서 Pod 객체를 제거합니다.
5. 한편 kubelet이 노드에서 종료를 시작하는 것과 **동시에**, 컨트롤 플레인은 이 Pod를 Service의 `EndpointSlice`에서 어떻게 표시할지 평가합니다. 이 시점부터 ReplicaSet도 이 Pod를 유효한 복제본으로 세지 않습니다.

여기서 놓치기 쉬운 점은 2번(노드의 kubelet)과 5번(컨트롤 플레인의 EndpointSlice 갱신)이 **독립적으로, 거의 동시에** 출발한다는 것입니다. 어느 쪽이 먼저 도착할지는 보장되지 않습니다. 게다가 5번에서 EndpointSlice가 바뀌어도, 그 변경이 모든 노드의 kube-proxy와 앞단 로드밸런서에 반영되기까지는 또 다른 시간이 걸립니다.

### 1.2 EndpointSlice: terminating은 "삭제 시작"을 뜻한다

`EndpointSlice` 문서에 따르면 EndpointSlice는 kube-proxy가 내부 트래픽을 어디로 보낼지 결정하는 **진실의 원천(source of truth)** 입니다. EndpointSlice의 엔드포인트에는 `serving`, `terminating`, `ready` 세 가지 조건이 있습니다(Kubernetes 1.26에서 stable).

| 조건 | 의미 (Pod 기준) |
|---|---|
| `serving` | 지금 응답을 제공하고 있어 서비스 트래픽의 대상으로 쓸 수 있음. Pod의 `Ready` 조건에 대응 |
| `terminating` | 엔드포인트가 종료 중. Pod가 삭제되기 시작한 시점(삭제 타임스탬프가 붙은 때, 대개 컨테이너가 끝나기 전)에 설정됨 |
| `ready` | 사실상 "`serving`이면서 `terminating`이 아님"의 축약. `publishNotReadyAddresses`가 켜진 Service에서는 항상 true |

핵심은 **terminating 엔드포인트의 `ready`는 항상 false**라는 점입니다. 이는 1.26 이전 버전과의 호환을 위한 것으로, 예전 로드밸런서들이 종료 중인 Pod를 일반 트래픽에 계속 쓰지 않게 하려는 장치입니다. 대신 종료 중인 Pod가 아직 연결을 받아 처리할 수 있는지는 `serving` 조건으로 따로 노출됩니다. 공식 튜토리얼의 예시에서도 삭제된 nginx Pod의 엔드포인트는 다음처럼 나타납니다.

```json
{
  "addresses": ["10.12.1.201"],
  "conditions": {
    "ready": false,
    "serving": true,
    "terminating": true
  }
}
```

그리고 Service 프록시(kube-proxy)는 원칙적으로 **terminating 엔드포인트를 무시**하지만, 모든 엔드포인트가 terminating인 경우에는 `serving`이면서 `terminating`인 엔드포인트로 트래픽을 보낼 수 있습니다. 이 예외가 롤링 업데이트 중 트래픽 유실을 줄여 주지만, 반대로 말하면 **"종료 중이라고 해서 모든 노드가 즉시 그 Pod로 보내기를 멈춘다"는 보장은 없다**는 뜻입니다.

### 1.3 502가 만들어지는 타임라인

종료 중인 Pod의 엔드포인트가 실제로 트래픽에서 빠지기까지는 여러 홉이 있습니다. 각 홉은 비동기입니다.

```text
t=0  Pod 삭제 요청 (deletionTimestamp 기록)
     │
     ├─ [노드] kubelet: preStop 훅 시작 ──────────────┐
     │                                               │ (훅이 끝나야 SIGTERM)
     ├─ [컨트롤 플레인] EndpointSlice: terminating=true, ready=false
     │      │
     │      ├─ kube-proxy (모든 노드): iptables/IPVS 규칙 갱신
     │      ├─ Ingress Controller / Service Mesh: 엔드포인트 목록 갱신
     │      └─ 외부 Load Balancer: 헬스체크 실패·대상 해제(drain)
     │
     │      ... 이 전파가 끝나기 전에 SIGTERM이 도착하면 ...
     │
     └─ [노드] SIGTERM → 애플리케이션이 소켓을 닫거나 프로세스 종료
            → 아직 옛 Pod로 보내던 프록시·LB는 연결 실패 → 502
```

정리하면 502는 대개 다음 세 경로 중 하나로 발생합니다.

- **경로 A — 전파 지연 경쟁**: EndpointSlice는 갱신됐지만 kube-proxy나 Ingress/LB가 아직 이전 엔드포인트로 트래픽을 보내는 중에 앱이 SIGTERM을 받고 소켓을 닫습니다.
- **경로 B — 살아 있는 keep-alive 연결**: 앞단 프록시가 Pod와 맺어 둔 지속 연결(HTTP/1.1 keep-alive, HTTP/2)이 남아 있어, 엔드포인트 목록에서 빠진 뒤에도 새 요청이 같은 연결로 들어옵니다. 앱이 즉시 연결을 끊으면 프록시는 502/503을 냅니다.
- **경로 C — 새 Pod 쪽 문제**: readinessProbe가 미흡하거나 `maxUnavailable`이 커서 새 Pod가 준비되기 전에 트래픽이 가거나, 이전 Pod가 먼저 내려가 용량이 부족해집니다. 롤링 배포 초반의 502는 이쪽일 때도 많습니다.

---

## 2. 종료 시퀀스의 정확한 순서와 시간 계산

### 2.1 terminationGracePeriodSeconds는 "단계별 제한"이 아니라 총 예산이다

`terminationGracePeriodSeconds`의 기본값은 30초입니다. 이 값은 각 단계에 따로 주어지는 것이 아니라, **preStop 훅 실행 시간과 컨테이너가 정상 종료하는 시간을 모두 합친 전체 예산**입니다. Container Lifecycle Hooks 문서의 예가 명확합니다.

예를 들어 `terminationGracePeriodSeconds`가 60이고 훅이 완료되는 데 55초, 컨테이너가 신호를 받고 정상 종료되는 데 10초가 걸리면, 유예 기간(60초)이 전체 시간(55+10초)보다 짧기 때문에 컨테이너는 정상 종료를 마치기 전에 강제 종료됩니다.

또 하나 중요한 규칙은 **유예 기간의 카운트다운이 preStop 훅이 실행되기 전에 시작**된다는 것입니다. 그리고 훅이 유예 기간을 넘겨서도 계속 실행 중이면 kubelet이 2초짜리 일회성 연장을 요청하지만, 이는 예외적인 안전장치일 뿐 설계에 포함할 값이 아닙니다. 훅이 유예 기간보다 길어지면 Pod는 비정상 강제 종료 절차로 들어갈 수 있습니다.

정리하면 다음 부등식이 성립해야 합니다.

```text
preStop 훅 시간 + 애플리케이션 graceful drain 시간 + 안전 여유
    ≤ terminationGracePeriodSeconds
```

### 2.2 preStop 훅은 SIGTERM보다 먼저, 반드시 끝나야 한다

preStop 훅은 API 요청에 의한 종료뿐 아니라 liveness/startup 프로브 실패, 선점(preemption), 자원 경합 등 관리 이벤트에 의한 종료 때도 호출됩니다. 훅은 **비동기로 실행되지 않습니다**. 훅 실행이 끝나야 TERM 신호가 전달됩니다. 훅이 멈춰 있으면 Pod는 `Terminating` 단계에 머무르다가 유예 기간이 지나면 강제 종료됩니다.

훅 핸들러는 세 가지 방식이 있습니다.

| 핸들러 | 실행 주체 | 특징과 주의점 |
|---|---|---|
| `exec` | 컨테이너 내부 | 컨테이너의 cgroup과 네임스페이스 안에서 명령을 실행. 소비한 자원은 컨테이너에 계산됨. `sleep` 바이너리가 없는 이미지(distroless 등)에서는 실패 |
| `httpGet` | kubelet | 컨테이너의 특정 엔드포인트에 HTTP 요청. 훅을 위해 앱에 별도 엔드포인트가 필요하고, 그 엔드포인트가 곧 종료를 시작하게 만들면 역효과 |
| `sleep` | kubelet | 지정한 시간만큼 대기. `PodLifecycleSleepAction` 피처 게이트로 도입: 1.29 알파, 1.30 베타(기본 활성), 1.34부터 stable. 이미지에 아무것도 필요 없음 |

`exec` 훅이 실패하면 kubelet은 컨테이너를 종료시키고 Pod 이벤트에 `FailedPreStopHook`을 남깁니다. 훅은 "최소 한 번(at least once)" 전달이 보장될 뿐이라, kubelet이 재시작되는 등의 드문 경우에는 같은 훅이 두 번 호출될 수도 있습니다. 훅 구현은 멱등하게 작성하는 편이 안전합니다.

### 2.3 애플리케이션 안에서 실제로 일어나는 일 — SIGTERM과 STOPSIGNAL

kubelet이 TERM을 보낼 때 컨테이너 런타임은 이미지의 `STOPSIGNAL` 값을 존중합니다. containerd와 CRI-O의 기본값은 SIGTERM입니다. 즉, 애플리케이션이 SIGTERM을 "지금 당장 죽으라"는 뜻으로 처리하면 preStop 훅이 아무리 길어도 소용이 없습니다. SIGTERM을 받은 뒤 애플리케이션이 해야 할 일은 다음과 같습니다.

- 새 연결(새 요청)을 받지 않습니다.
- 이미 처리 중인 요청과, 이미 열려 있는 연결의 진행 중 요청을 끝까지 처리합니다.
- 응답을 마치고 연결을 정상적으로 닫습니다.
- 남은 리소스(커넥션 풀, 메시지 컨슈머 등)를 정리합니다.

Spring Boot 내장 서버(Tomcat, Jetty, Reactor Netty)는 이 과정을 "graceful shutdown"으로 구현합니다. Spring Boot 4.2.1 문서 기준으로 graceful shutdown은 세 내장 서버 모두에서 **기본 활성화**되어 있고, 애플리케이션 컨텍스트를 닫는 과정의 가장 이른 단계(`SmartLifecycle` 빈 정지의 첫 단계)에서 수행됩니다. 타임아웃 동안 기존 요청은 완료까지 허용되지만 새 요청은 허용되지 않습니다. Jetty, Reactor Netty, Tomcat은 네트워크 계층에서 새 요청 받기를 멈춥니다.

참고로 Spring Boot 2.3에서 이 기능이 소개된 뒤 3.x까지는 `server.shutdown=graceful`을 직접 켜야 하는 옵션이었습니다. 문서 기준 4.x에서는 기본값이 graceful이므로, 운영 중인 버전의 문서를 확인해 기본값을 가정하지 않는 편이 좋습니다.

### 2.4 시간 예산 예시

다음은 전형적인 예산입니다. 실제 값은 클러스터의 kube-proxy 동기화 주기와 앞단 로드밸런서 설정, 요청 처리 시간(p99)을 보고 정해야 합니다.

| 항목 | 예시 값 | 역할 |
|---|---|---|
| preStop `sleep` | 15초 | EndpointSlice 변경이 kube-proxy·Ingress·LB에 전파될 시간을 벌어 줌. 이 동안 앱은 계속 정상 응답 |
| 서버 graceful shutdown 상한 | 20초 (`server.shutdown.grace-period`) | SIGTERM 이후 진행 중 요청을 끝내는 상한 |
| 스프링 컨텍스트 정지 상한 | 25초 (`spring.lifecycle.timeout-per-shutdown-phase`) | 종료 단계 전체의 상한 |
| 안전 여유 | 10초 이상 | GC 지연, 느린 요청, 스케줄링 편차 |
| `terminationGracePeriodSeconds` | 60초 | 15 + 20 + 여유 ≈ 45초 < 60초 |

여기서 흔한 실수는 `terminationGracePeriodSeconds`를 30초 기본값으로 두고 preStop에 20초를 넣는 것입니다. 그러면 앱에 SIGTERM이 도착한 뒤 남은 시간은 약 10초뿐이라, 20초가 걸리는 요청은 도중에 SIGKILL로 끊깁니다.

---

## 3. 502를 막는 표준 설정 — Spring Boot + Kubernetes

### 3.1 Deployment YAML 전체 예제

아래 예제는 Spring Boot 애플리케이션을 3개 복제본으로 운영하면서 롤링 배포 중 502를 막기 위한 설정입니다. 핵심은 `maxUnavailable: 0`, `readinessProbe`, `preStop`, `terminationGracePeriodSeconds` 네 가지를 함께 쓰는 것입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
  labels:
    app: order-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: order-api
  template:
    metadata:
      labels:
        app: order-api
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: order-api
          image: registry.example.com/order-api:1.4.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: http
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 15
```

각 설정의 이유는 다음과 같습니다.

- `maxUnavailable: 0`, `maxSurge: 1` — 새 Pod가 Ready가 되기 전까지 이전 Pod를 줄이지 않습니다. Deployment 문서에 따르면 종료 중인 Pod는 `availableReplicas` 계산에서 빠지며, 롤링 업데이트가 끝난 뒤에도 `terminationGracePeriodSeconds`가 만료될 때까지는 Pod 수가 `replicas + maxSurge`보다 많이 보일 수 있습니다. 즉 종료 유예 시간 동안은 자원이 일시적으로 더 쓰입니다.
- `readinessProbe` — 새 Pod가 실제로 요청을 처리할 수 있을 때만 Service 엔드포인트에 들어오게 합니다. 프로브가 실패하면 EndpointSlice 컨트롤러가 해당 Pod의 IP를 모든 관련 Service의 EndpointSlice에서 제거합니다. `periodSeconds: 5`는 준비 완료를 최대 5초 안에 감지하겠다는 뜻입니다.
- `livenessProbe` — 프로세스가 교착 상태 등으로 회복 불가능할 때만 재시작을 유도합니다. 종료 중에는 종료 절차가 우선합니다.
- `preStop.sleep: 15` — 위에서 설명한 전파 지연을 흡수합니다. 1.29 이하 클러스터라면 이 핸들러가 없으므로 `exec`로 대체합니다.

구형 클러스터에서 `sleep` 핸들러 대신 쓰는 예는 다음과 같습니다.

```yaml
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 15"]
```

이 `exec` 방식은 이미지 안에 `/bin/sh`와 `sleep`이 있어야 합니다. `gcr.io/distroless/java` 같은 이미지에서는 셸이 없어 훅이 실패하고 `FailedPreStopHook` 이벤트가 남습니다. 이 경우에는 클러스터를 1.30 이상으로 올려 `sleep` 핸들러를 쓰거나, 셸을 포함한 이미지를 쓰거나, kubelet이 직접 호출하는 `httpGet` 핸들러로 대체해야 합니다.

참고로 사이드카 컨테이너(initContainers에 `restartPolicy: Always`로 정의된 컨테이너)가 있는 Pod에서는 kubelet이 마지막 메인 컨테이너가 완전히 끝난 뒤에야 사이드카에 TERM을 보냅니다. 사이드카는 Pod 스펙에 정의된 역순으로 종료됩니다. 메인 컨테이너의 종료가 느리면 사이드카 종료도 함께 늦어지고, 유예 기간이 모자라면 강제 종료될 수 있습니다.

### 3.2 Spring Boot 설정

```yaml
server:
  shutdown: graceful
  shutdown.grace-period: 20s
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
```

- `server.shutdown: graceful` — 4.x에서는 기본값이지만, 버전을 올리거나 내릴 때 의도가 드러나도록 명시해 두는 편이 좋습니다. `immediate`로 바꾸면 graceful shutdown이 꺼집니다.
- `server.shutdown.grace-period` — 웹 서버가 graceful shutdown을 기다리는 최대 시간입니다(문서 기본값 30초). 음수면 무한정, 0이면 즉시 강제 종료로 해석됩니다. 이 값을 요청 처리의 p99 상한을 기준으로 잡습니다.
- `spring.lifecycle.timeout-per-shutdown-phase` — 같은 phase에 속한 `SmartLifecycle` 빈들의 정지 타임아웃입니다(기본값 30초). 웹 서버 종료 시간이 이 값보다 길면 컨텍스트가 먼저 시간 초과로 넘어갈 수 있으므로, `grace-period`보다 크거나 같게 잡습니다.

주의할 점이 하나 있습니다. Spring Boot 문서는 IDE에서 애플리케이션을 중지하면 SIGTERM을 제대로 보내지 않아 graceful shutdown이 즉시 될 수 있다고 경고합니다. 로컬 실행 결과만 보고 운영에서도 된다고 판단하면 안 되고, 컨테이너 환경에서 `kill -TERM <pid>`로 실제 동작을 확인해야 합니다.

### 3.3 Nginx를 앞단에 둘 때 — SIGQUIT과 종료 타임아웃

Nginx는 신호에 따라 종료 방식이 다릅니다. **SIGQUIT은 graceful shutdown**(새 연결을 받지 않고 기존 요청을 마친 뒤 종료), SIGTERM은 빠른 종료입니다. 공식 nginx 컨테이너 이미지의 Dockerfile은 `STOPSIGNAL SIGQUIT`를 선언하고 있으므로, Kubernetes가 TERM 신호를 보내는 시점에 nginx는 SIGQUIT을 받아 graceful하게 종료됩니다. 직접 만든 이미지나 다른 베이스 이미지를 쓴다면 이 부분을 확인해야 합니다.

```nginx
server {
    listen 80;
    keepalive_timeout 65s;
    worker_shutdown_timeout 20s;
}
```

`worker_shutdown_timeout`은 graceful shutdown 중인 워커 프로세스가 클라이언트의 남은 요청을 기다리다 강제로 끊는 상한입니다. 이 값이 `terminationGracePeriodSeconds - preStop sleep`보다 커야 합니다. 그리고 Nginx 앞단(예: Nginx Ingress나 상위 프록시)이 Nginx까지 keep-alive 연결을 유지하고 있다면, 그 연결이 닫히는 순간에도 같은 종류의 502가 생길 수 있으므로 상위 구간에도 동일한 드레인 전략이 필요합니다.

### 3.4 preStop을 어떻게 설계할까 — "앱을 먼저 끄지 않는" 것이 포인트

preStop은 두 가지 목적으로 쓰입니다.

1. **호출 시점을 지연**해서 EndpointSlice 변경과 로드밸런서 해제가 퍼질 시간을 벌어 줍니다(`sleep`).
2. **종료 직전 외부에 내려가는 상태를 알리거나** 남은 작업을 마무리합니다(`httpGet` 또는 스크립트).

자주 보는 안티패턴은 preStop에서 애플리케이션의 종료 엔드포인트를 바로 호출해 서버를 먼저 내려 버리는 것입니다. 이러면 EndpointSlice 전파가 끝나기 전부터 이 Pod로 온 요청이 실패하므로, 지연의 목적과 정반대가 됩니다. 순서는 "프록시가 보내기를 멈출 때까지 기다린다 → 그다음 SIGTERM으로 앱이 graceful하게 내려간다"입니다. preStop에서 흐름 제어를 하고 싶다면 "종료 시작"이 아니라 "readiness 실패를 알리는" 정도에 그치는 편이 안전합니다.

---

## 4. 그래도 502가 남는다면 — 전파 지연과 앞단 확인

### 4.1 kube-proxy 규칙 갱신은 즉시가 아니다

EndpointSlice가 바뀌어도 노드마다 동작하는 kube-proxy가 규칙을 다시 계산해 적용하는 데는 시간이 걸립니다. kube-proxy 레퍼런스에서 확인한 기본값은 다음과 같습니다.

| 플래그 | 기본값 | 의미 |
|---|---|---|
| `--iptables-sync-period` | 30s | iptables 규칙 재동기화·정리 작업의 주기 |
| `--iptables-min-sync-period` | 1s | 규칙 재동기화 사이의 최소 간격. 0이면 Service/EndpointSlice 변경마다 즉시 재동기화 |
| `--ipvs-sync-period` | 30s | IPVS 모드의 동기화 주기 |
| `--ipvs-min-sync-period` | 1s | IPVS 모드의 최소 재동기화 간격 |

IPVS와 iptables 모드 모두 EndpointSlice 변경을 watch로 받지만, 각 노드의 규칙 반영 시점에는 차이가 생길 수 있습니다. 노드가 많을수록, 규칙이 복잡할수록 편차가 커집니다. 그러므로 preStop sleep은 "1~2초면 충분하다"가 아니라, "이 클러스터에서 규칙 갱신과 앞단 갱신이 끝나기까지 걸리는 최악의 시간"을 기준으로 잡아야 합니다. 공식 문서가 특정 초 수를 권장하지 않는 이유이기도 합니다. 운영 중인 클러스터에서 직접 측정해 결정하는 값입니다.

### 4.2 readinessProbe는 "종료 신호"가 아니다

흔히 "preStop에서 readiness 프로브를 실패시켜 EndpointSlice에서 빼고 나서 종료하면 된다"고 설명합니다. 하지만 Kubernetes 문서는 이렇게 말합니다.

- readiness 프로브가 실패하면 EndpointSlice 컨트롤러가 Pod IP를 EndpointSlice에서 제거합니다.
- 반대로 "Pod가 삭제될 때 요청을 드레인하고 싶다고 해서 readiness 프로브가 꼭 필요한 것은 아니다. Pod가 삭제되면 EndpointSlice의 해당 엔드포인트 조건이 갱신되어 ready가 false가 되므로 로드밸런서가 일반 트래픽에 쓰지 않는다."

readiness 프로브는 컨테이너의 전체 수명 동안 계속 실행되며, 종료 중에도 앱이 정상 응답하면 계속 성공합니다. 즉 readiness 프로브 자체가 종료를 감지해 주는 것이 아니라, **deletionTimestamp가 붙는 순간 컨트롤 플레인이 terminating 조건을 세팅**하는 것입니다. 반대로 말하면 readiness 프로브는 종료 시점의 드레인을 위해 필수는 아니지만, **새 Pod가 준비되기 전에 트래픽을 받지 않도록 하는 데는 필수**입니다. 두 역할을 혼동하면 "readiness 프로브를 켰는데 왜 롤아웃 초반에 502가 나냐"는 상황이 됩니다.

### 4.3 앞단 로드밸런서의 드레인은 쿠버네티스 밖의 문제다

쿠버네티스의 Service를 로드밸런서가 직접 보고 있는 경우(예: Ingress Controller, 클라우드 LB의 IP 모드 대상 그룹)에는 엔드포인트 갱신과 별개로 LB 자신의 드레인 시간이 있습니다. AWS Elastic Load Balancing 문서를 보면 Application Load Balancer의 대상 그룹에서 **deregistration delay의 기본값은 300초**이고, 설정 범위는 0~3600초입니다. ELB는 등록 해제 중인 대상에 새 요청을 보내지 않지만, 드레인 중인 대상을 대상 그룹에서 완전히 빼는 것은 이 지연 이후입니다. 그리고 대상이 드레인 시간이 끝나기 전에 연결을 끊으면 클라이언트는 500번대 오류를 받습니다.

여기서 확인할 점은 두 가지입니다.

- Pod의 `terminationGracePeriodSeconds`(예: 60초)보다 LB의 드레인 대기나 헬스체크 주기가 훨씬 긴 구조라면, LB는 아직 이 Pod를 대상으로 여기는데 Pod는 이미 사라진 상태가 생깁니다. 이 경우 파드 쪽 설정만으로는 502를 막을 수 없고, LB의 헬스체크·드레인 설정을 함께 조정해야 합니다.
- 반대로 LB의 드레인 시간 때문에 종료가 지나치게 오래 걸린다면, 드레인 시간을 줄이고 Pod의 graceful shutdown에 맞춰 조율합니다.

### 4.4 롤링 배포 전략과의 상호작용

Deployment 문서에 따르면 RollingUpdate의 `maxUnavailable` 기본값은 25%이고, 종료 중인 Pod는 `availableReplicas` 계산에서 빠집니다. 복제본이 적을 때 이 기본값을 그대로 두면 문제가 생깁니다.

- `replicas: 1`이면 `maxUnavailable: 25%`는 내림으로 0, `maxSurge: 25%`는 올림으로 1이 되어 신규 Pod를 먼저 띄웁니다. 이 경우 신규 Pod의 readiness가 핵심입니다.
- `replicas: 4`에서 `maxUnavailable: 25%`는 1입니다. 새 Pod가 아직 준비되지 않았는데 이전 Pod 1개가 먼저 내려가면 남은 용량이 줄어 502가 날 수 있습니다. 무중단을 원하면 `maxUnavailable: 0`을 명시합니다.
- `minReadySeconds`는 새 Pod가 Ready 상태를 유지해야 "사용 가능"으로 인정되는 최소 시간입니다(기본값 0). 준비 직후 불안정한 애플리케이션이라면 이 값을 몇 초 두면 롤아웃 중 조기 전환이 줄어듭니다.

또한 노드 드레인(`kubectl drain`) 같이 Eviction API를 쓰는 축출도 Pod의 유예 기간을 존중합니다. 이때는 PodDisruptionBudget으로 한 번에 내려가는 복제본 수를 제한하는 것이 함께 필요합니다.

---

## 5. 검증하는 방법 — 설정을 넣었으면 실제로 확인한다

아래는 클러스터에서 직접 확인할 때 쓰는 명령입니다. 특정 수치를 단정하지 않고, 실제 상태를 관찰하는 데 목적이 있습니다.

### 5.1 종료 중 EndpointSlice 조건 보기

```bash
kubectl get endpointslice -l kubernetes.io/service-name=order-api -o yaml
```

Pod를 삭제한 직후 이 명령을 반복해서 보면, 종료 중인 Pod의 엔드포인트가 `ready: false`, `terminating: true`로 바뀌고 `serving`이 남아 있는지 확인할 수 있습니다. Pod가 완전히 삭제되면 해당 엔드포인트도 사라집니다.

### 5.2 Pod 이벤트와 강제 종료 여부 확인

```bash
kubectl describe pod -l app=order-api
kubectl get events --field-selector reason=FailedPreStopHook
```

`FailedPreStopHook` 이벤트가 보이면 preStop 명령이 컨테이너 안에서 실행되지 못한 것입니다. 대표적으로 distroless 이미지에 `exec sleep`을 넣은 경우입니다. 또 Pod 이벤트의 타임스탬프와 컨테이너 종료 시각을 비교해, preStop과 유예 기간이 예산 안에서 끝났는지 봅니다.

### 5.3 롤아웃 중 응답 코드 관찰

스테이징에서 롤아웃을 반복하면서 동시에 요청 로그를 남기면 502가 실제로 사라졌는지 확인할 수 있습니다.

```bash
kubectl rollout restart deployment/order-api
while true; do
  curl -s -o /dev/null -w "%{http_code}\n" https://staging.example.com/health
  sleep 0.2
done
```

주의할 점은, 요청을 오래 유지하는(커넥션을 재사용하는) 클라이언트와 매번 새 연결을 만드는 클라이언트의 결과가 다르다는 것입니다. 실제 사용자 경로와 같은 클라이언트로 재현해야 합니다.

### 5.4 로그에서 종료 시퀀스 확인

Spring Boot의 graceful shutdown 로그(`Graceful shutdown complete` 등)와 앱 로그의 종료 시각이 preStop sleep 이후에 찍히는지 확인합니다. SIGTERM 직후 바로 `Killed` 흔적이나 스택트레이스가 보이면 graceful shutdown이 꺼져 있거나 타임아웃이 너무 짧은 것입니다.

---

## 6. 정리 — 증상별 원인과 대응 체크리스트

| 증상 | 흔한 원인 | 대응 |
|---|---|---|
| 롤아웃 중 간헐적 502/503 | EndpointSlice·kube-proxy·LB 전파 전에 이전 Pod가 SIGTERM으로 소켓을 닫음 | preStop `sleep`으로 전파 시간 확보, 앱은 graceful shutdown |
| preStop을 넣었는데도 502 | `sleep`이 너무 짧거나, 앱이 SIGTERM에 즉시 종료하거나, preStop이 앱을 먼저 내림 | 전파 시간을 측정해 sleep 결정, `server.shutdown=graceful` 확인, preStop에서 종료 엔드포인트 호출 금지 |
| Pod가 30초에 강제로 사라짐 | `terminationGracePeriodSeconds` 기본값 30초 < preStop + drain | 총 예산(preStop + drain + 여유)을 계산해 값을 올림 |
| `FailedPreStopHook` 이벤트 | distroless 등 이미지에 `sleep`·`/bin/sh` 없음 | `preStop.sleep` 핸들러(1.30 베타, 1.34 stable) 또는 `httpGet`, 셸 포함 이미지 |
| 롤아웃 초반 502 | 새 Pod-ready 전에 이전 Pod가 내려감 | `maxUnavailable: 0`, readinessProbe, 필요 시 `minReadySeconds` |
| 종료 중인데 엔드포인트가 `serving: true` | 정상 동작(종료 중에도 응답 가능) | `ready`가 false이므로 일반 트래픽에서는 빠짐. `serving`은 드레인용 |
| 오래 유지되는 연결에서만 502 | 앞단 프록시의 upstream keep-alive, HTTP/2 연결이 종료 중 Pod에 새 요청을 보냄 | 서버 drain 타임아웃 확보, 닫히는 연결을 프록시가 재시도하도록 설정 |
| 파드는 빨리 사라지는데 LB에만 502 | LB 드레인·헬스체크 설정(예: ALB deregistration delay 기본 300초)과 Pod 유예 기간 불일치 | LB 설정과 Pod 종료 예산을 함께 조정 |

핵심을 한 문장으로 줄이면 이렇습니다. **502를 막는 것은 "종료를 늦추는 것" 하나가 아니라, (1) EndpointSlice·프록시·LB가 새 트래픽을 보내지 않게 되는 시간을 preStop sleep으로 흡수하고, (2) 그 뒤 SIGTERM을 받은 애플리케이션이 진행 중 요청을 스스로 마무리하며, (3) 이 두 시간의 합이 terminationGracePeriodSeconds 안에 들어오도록 예산을 맞추는 것**입니다. 이 세 가지를 각각의 공식 문서에서 확인한 뒤 클러스터의 실제 전파 시간을 재어 값을 정하면, 롤링 배포 중 반복되던 502는 사라집니다.

### 참고 문서

- Pod Lifecycle, Kubernetes: `https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/`
- Termination of Pods, Kubernetes: `https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/`
- Container Lifecycle Hooks, Kubernetes: `https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/`
- EndpointSlices, Kubernetes: `https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/`
- Explore Termination Behavior for Pods And Their Endpoints, Kubernetes: `https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/`
- Liveness, Readiness, and Startup Probes, Kubernetes: `https://kubernetes.io/docs/concepts/workloads/pods/probes/`
- Deployments, Kubernetes: `https://kubernetes.io/docs/concepts/workloads/controllers/deployment/`
- Sidecar Containers, Kubernetes: `https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/`
- kube-proxy command-line reference, Kubernetes: `https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/`
- Feature Gates, Kubernetes (`PodLifecycleSleepAction`, `SidecarContainers`): `https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/`
- Graceful Shutdown, Spring Boot 4.2.1 Reference: `https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html`
- Spring Boot Application Properties (`server.shutdown`, `server.shutdown.grace-period`, `spring.lifecycle.timeout-per-shutdown-phase`): `https://docs.spring.io/spring-boot/appendix/application-properties/index.html`
- Edit target group attributes for your Application Load Balancer, AWS: `https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html`
- docker-nginx, STOPSIGNAL SIGQUIT: `https://github.com/nginx/docker-nginx`

---

Kubernetes, GracefulShutdown, preStop, terminationGracePeriodSeconds, EndpointSlice, 롤링배포, K8s
