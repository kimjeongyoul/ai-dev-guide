# [K8s 심화] 파드 OOMKilled(exit code 137)와 CrashLoopBackOff: requests·limits와 JVM 컨테이너 진단

Spring Boot 파드가 며칠에 한 번씩, 또는 부하가 몰리는 시간마다 재시작됩니다. `kubectl get pods`에는 `CrashLoopBackOff`나 `OOMKilled`가 보이고, `kubectl describe pod`에는 `Exit Code: 137`이 찍혀 있습니다. 그런데 애플리케이션 로그를 열어 보면 `OutOfMemoryError`도 없고, Java 힙 사용률은 한도의 60% 정도였습니다.

이 상황에서 많은 팀이 `limits.memory`를 두 배로 올리거나 `-Xmx`를 키웁니다. 그러면 며칠은 조용하다가, 이번에는 다른 파드가 죽거나 노드 전체가 메모리 압박에 빠집니다. 원인은 하나가 아니라, `requests`·`limits`·QoS·cgroup 한도·JVM 힙 계산이 각각 다른 값을 보고 다른 시점에 작동하기 때문입니다.

본 아티클에서는 종료 코드 137과 `OOMKilled`와 `CrashLoopBackOff`가 각각 무엇을 뜻하는지, `requests`와 `limits`가 스케줄러와 커널 cgroup 어디에 작용하는지, JVM이 컨테이너 한도를 어떻게 읽어 힙을 계산하는지, 그리고 OOM의 증거를 `kubectl`, cgroup 파일, JVM 도구로 어떤 순서로 확인하고 설정으로 막는지를 분석합니다.

이 글의 근거는 2026-12-31부터 2027-01-01까지 확인한 Kubernetes 공식 문서(현재 문서 기준 1.38), Linux 커널 cgroup v2 문서, Oracle Java SE 25 `java`·`jcmd` 명령 문서와 OpenJDK 소스(`osContainer_linux.cpp`, `cgroupV2Subsystem_linux.cpp`), Kubernetes 소스(`pkg/kubelet/qos/policy.go`, `pkg/kubelet/oom/*`), CRI API 정의와 containerd 소스, cAdvisor 메트릭 정의입니다. 필자가 별도의 클러스터에서 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 명령 출력은 형식을 설명하기 위한 예시입니다.

---

## 1. OOMKilled, exit code 137, CrashLoopBackOff는 서로 다른 정보다

### 1.1 Exit Code 137은 "SIGKILL로 끝났다"는 뜻이다

Linux에서 프로세스가 시그널로 종료되면 종료 코드는 `128 + 시그널 번호`가 됩니다. `SIGKILL`은 9번이므로 137은 `128 + 9`, 즉 **프로세스가 `SIGKILL`으로 강제 종료됐다**는 의미입니다. 여기에는 `SIGKILL`을 보낸 주체가 누구인지, 왜 보냈는지가 들어 있지 않습니다.

컨테이너 런타임은 컨테이너가 끝나면 종료 코드와 함께 이유 문자열(`reason`)을 남깁니다. CRI API 정의(`api.proto`)는 이 필드에 대해 "cgroup 기반 Out-of-Memory killer에 의해 종료된 컨테이너라면 반드시 `OOMKilled`로 설정해야 한다"고 규정합니다. containerd의 CRI 서버 코드는 종료 코드 0이면 `Completed`, 0이 아니면 `Error`, OOM으로 죽었으면 `OOMKilled`를 사용합니다.

여기서 중요한 결론이 나옵니다. **종료 코드 137만 보고 OOM이라고 단정하면 안 됩니다.** kubelet이 컨테이너를 강제로 끝낼 때도 `SIGKILL`이 갑니다. 예를 들어 liveness probe가 실패하면 kubelet은 컨테이너에 `SIGTERM`을 보내고 `terminationGracePeriodSeconds`(기본 30초)가 지나면 `SIGKILL`을 보내는데, 유예 시간이 0초이거나 애플리케이션이 `SIGTERM`을 처리하지 못하면 종료 코드는 137이 되지만 이유는 `OOMKilled`가 아니라 `Error`입니다. 반대로 `OOMKilled`가 원인을 확정해 주므로, 종료 코드와 이유를 함께 봐야 합니다.

### 1.2 OOMKilled는 커널이 컨테이너 cgroup 한도에서 프로세스를 죽인 결과다

Kubernetes 공식 문서는 메모리 `limits`가 어떻게 강제되는지 이렇게 설명합니다. CPU 한도는 커널이 스로틀링으로 즉시 막지만, **메모리 한도는 커널이 OOM kill로 강제하며 반응적으로 작동**합니다. 컨테이너가 한도를 넘겨 사용하면 커널이 메모리 압박을 감지하는 시점에 그 프로세스를 종료할 수 있습니다. 즉 한도를 조금 넘겼다고 즉시 죽는 것이 아니라, 회수할 수 있는 메모리가 부족해지는 순간에 죽습니다.

리눅스 커널 cgroup v2 문서에 따르면 컨테이너 cgroup의 한도는 `memory.max` 파일에 바이트 단위로 들어가고, 이 값에 도달해 더 이상 메모리를 줄일 수 없으면 **그 cgroup 안에서 OOM killer가 호출**됩니다. cgroup에서 호출된 OOM killer는 `memory.oom.group` 값과 관계없이 그 cgroup 바깥의 프로세스는 죽이지 않습니다. 컨테이너 안에 Java 프로세스 하나만 떠 있다면 그 프로세스가 희생되고, 컨테이너가 종료되면서 런타임이 종료 코드 137과 이유 `OOMKilled`를 남깁니다.

cgroup 메모리 회계에는 익명 메모리(Java heap, Metaspace, 스레드 스택, 다이렉트 버퍼, JNI와 네이티브 라이브러리)뿐 아니라 파일 캐시도 포함됩니다. 커널은 OOM을 부르기 전에 회수 가능한 파일 캐시부터 비웁니다. 그래서 **파일 캐시가 많은 컨테이너는 회수 가능한 몫이 줄어들지 않아 OOM이 나기 쉽고, 반대로 익명 메모리는 회수할 수 없으므로 한도에 닿는 순간 곧바로 죽는 쪽이 Java 프로세스**입니다.

> `OOMKilled`는 "JVM이 메모리가 부족하다고 예외를 던졌다"가 아니라 "커널이 컨테이너 cgroup 한도에서 프로세스를 `SIGKILL`로 종료했다"는 뜻입니다. 그래서 Java 로그에는 `OutOfMemoryError`도, 힙 덤프도 남지 않는 경우가 많습니다.

### 1.3 CrashLoopBackOff는 원인이 아니라 kubelet의 재시작 대기 상태다

`CrashLoopBackOff`는 장애의 원인이 아니라 **kubelet이 컨테이너 재시작을 백오프로 미루고 있는 상태**입니다. Kubernetes 문서는 이것이 Pod의 `phase`가 아니라 `kubectl` 표시 필드(컨테이너의 waiting 이유)라고 설명합니다. 그래서 `kubectl get pods`의 STATUS가 `CrashLoopBackOff`여도 Pod의 `status.phase`는 `Running`일 수 있습니다.

재시작 간격은 문서에 적힌 대로 지수 백오프입니다. 첫 번째 충돌 뒤에는 즉시 재시작을 시도하고, 반복해서 죽으면 10초, 20초, 40초처럼 두 배씩 늘어나며 최대 300초(5분)에서 멈춥니다. 컨테이너가 문제없이 10분 동안 실행되면 백오프 타이머가 초기화됩니다.

최근 버전에서는 이 최대 간격을 kubelet 설정으로 조정할 수 있습니다. `KubeletCrashLoopBackOffMax` 기능 게이트(베타 1.35, 기본 활성화)가 켜져 있으면 kubelet 설정의 `crashLoopBackOff.maxContainerRestartPeriod`로 최대 백오프를 정할 수 있고, 문서와 검증 코드에 따르면 범위는 1초에서 300초, 지정하지 않으면 내부 기본값 300초입니다.

정리하면 `CrashLoopBackOff`는 "계속 죽어서 재시작을 늦추고 있다"는 사실만 말합니다. **왜 죽는지는 `lastState.terminated`의 `reason`과 `exitCode`, 이전 로그, 이벤트에서 읽어야 합니다.** 둘이 함께 보일 때는 "OOMKilled로 죽어서 재시작을 반복하다가, 어느 시점에는 재시작 대기 중이라 화면에 CrashLoopBackOff가 보인다"로 이해하면 됩니다.

**표 1.1 자주 헷갈리는 네 가지 표시**

| 표시 | 어디에 나타나나 | 의미 | 다음에 볼 것 |
|---|---|---|---|
| Exit Code 137 | `describe pod`의 Last State, `status.containerStatuses[].lastState.terminated.exitCode` | 프로세스가 `SIGKILL`로 종료됨 | `reason`이 `OOMKilled`인지 `Error`인지 |
| Reason: OOMKilled | 컨테이너 종료 상태 | cgroup 기반 OOM killer가 종료 | cgroup `memory.events`의 `oom_kill`, 노드 커널 로그 |
| CrashLoopBackOff | `kubectl get pods`의 STATUS, 컨테이너 waiting 이유 | 재시작 백오프 대기 중 | `lastState.terminated`, `kubectl logs --previous` |
| Evicted | `kubectl get pods`의 STATUS, Pod `phase`는 Failed | kubelet이 노드 압박으로 파드를 퇴거 | `describe pod`의 Message, 노드 `MemoryPressure` |

### 1.4 137, OOMKilled, CrashLoopBackOff가 함께 보이는 타임라인

세 표시가 한 파드에서 함께 나오는 전형적인 순서는 다음과 같습니다.

```text
1. Pod 시작, JVM이 컨테이너 memory.max를 읽어 힙 상한 결정
2. 트래픽 증가, Java heap 커밋과 Metaspace, 스레드 스택, 다이렉트 버퍼가 함께 증가
3. cgroup memory.current가 memory.max에 도달, 회수 가능한 파일 캐시가 바닥남
4. 커널 OOM killer가 컨테이너 cgroup 안의 Java 프로세스를 SIGKILL
5. 런타임이 종료 코드 137, 이유 OOMKilled 기록, kubelet이 첫 재시작을 즉시 시도
6. 다시 같은 지점에서 죽으면 10초, 20초, 40초 간격으로 재시작이 밀림
7. 이 대기 시간에 kubectl STATUS가 CrashLoopBackOff로 표시됨
```

참고로 종료 코드 143은 `128 + 15`로 `SIGTERM`에 의한 정상 종료(유예 시간 안의 롤링 배포 종료 등)이고, 139는 `128 + 11`로 `SIGSEGV`, 1은 애플리케이션이 스스로 0이 아닌 코드로 끝난 경우입니다. 137과 143을 구분하면 "강제 종료인지 정상 신호인지"를 먼저 가를 수 있습니다.

---

## 2. requests와 limits는 서로 다른 곳에 작용한다

### 2.1 requests는 스케줄링의 근거, limits는 커널의 한도

Kubernetes 문서는 두 값을 이렇게 구분합니다. `requests`는 스케줄러가 파드를 어느 노드에 놓을지 정할 때 합산하는 값이고, 노드에 여유가 있으면 컨테이너는 `requests`보다 더 사용할 수 있습니다. `limits`는 kubelet과 컨테이너 런타임이 커널에 설정하는 한도입니다. Linux 노드에서는 cgroup으로 강제됩니다.

메모리에서 두 값의 역할은 더 비대칭입니다. 문서에 따르면 메모리 `requests`는 주로 스케줄링에 쓰이고, cgroup v2 노드에서 컨테이너 런타임이 `memory.min`이나 `memory.low` 같은 힌트로 쓸 수는 있습니다. 반면 `memory.limit`은 해당 cgroup의 `memory.max`가 되어 커널 OOM을 부릅니다. **`requests`는 커널이 강제하는 상한이 아닙니다.** 컨테이너가 `requests`를 넘겨 쓰고 노드 전체 메모리가 부족해지면 kubelet의 노드 압박 퇴거나 노드 OOM killer의 대상이 되지만, 그것은 컨테이너 한도에 의한 OOMKilled와는 다른 경로입니다.

**표 2.1 requests와 limits가 각각 어디에 쓰이는가**

| 항목 | `requests.memory` | `limits.memory` |
|---|---|---|
| 스케줄러 배치 판단 | 합산해서 노드 용량과 비교 | 사용하지 않음 |
| 컨테이너 cgroup 설정 | 기본은 설정하지 않음. MemoryQoS 보호 정책을 켜면 `memory.min`/`memory.low` 힌트 | `memory.max`로 설정 |
| 초과 시 결과 | 노드에 여유가 있으면 그대로 사용 | 커널이 OOM killer로 프로세스 종료 |
| QoS 분류 | limits와 함께 판정 | requests와 함께 판정 |
| 노드 압박 퇴거 순서 | usage가 requests를 넘었는지가 기준 | 직접 쓰지 않음 |
| `oom_score_adj` 계산 | Burstable에서 분자로 사용 | 직접 쓰지 않음 |
| JVM 힙 계산 | JVM이 읽지 않음 | JVM이 `memory.max`를 읽음 |

### 2.2 컨테이너 메모리 한도가 실제로 놓이는 파일: cgroup v2

Kubernetes는 cgroup v2를 1.25에서 안정 기능으로 분류했고, 요구 사항은 리눅스 커널 5.8 이상과 cgroup v2를 지원하는 컨테이너 런타임, systemd cgroup 드라이버입니다. 현재 문서(1.38)는 cgroup v1을 1.35에서 Deprecated로 표시하며, kubelet 설정 `failCgroupV1`의 기본값이 `true`라서 cgroup v1 노드에서는 kubelet이 기본적으로 시작하지 않습니다. 2026년 말 기준 새 클러스터라면 컨테이너 메모리 한도는 cgroup v2 파일로 확인하는 것이 맞습니다.

커널 cgroup v2 문서가 정의하는 메모리 관련 파일은 다음과 같습니다.

- `memory.max`: 메모리 사용의 하드 한도입니다. 도달했고 더 줄일 수 없으면 cgroup에서 OOM killer가 호출됩니다. 기본값은 `max`(무제한)입니다.
- `memory.high`: 스로틀 경계입니다. 넘으면 프로세스가 회수 압박을 받지만 OOM killer는 부르지 않습니다.
- `memory.current`: 현재 사용량입니다.
- `memory.peak`: cgroup이 만들어진 뒤(또는 리셋 뒤) 기록된 최대 사용량입니다.
- `memory.events`: `low`, `high`, `max`, `oom`, `oom_kill`, `oom_group_kill` 같은 사건 횟수가 누적됩니다. `oom`은 한도에 닿아 할당이 실패할 상황이었던 횟수, `oom_kill`은 OOM killer가 실제로 죽인 프로세스 수입니다.
- `memory.oom.group`: cgroup을 쪼갤 수 없는 단위로 취급할지 정합니다. 기본값은 0입니다.
- `memory.swap.max`, `memory.swap.current`: 스왑 한도와 사용량입니다.

스왑은 Kubernetes에서 별도 정책을 가집니다. `NodeSwap` 기능 게이트는 1.34에서 안정화됐지만, 컨테이너가 실제로 스왑을 쓰는지는 kubelet 설정 `memorySwap.swapBehavior`가 정합니다. kubelet 설정 문서 기준 기본값은 `NoSwap`(워크로드가 스왑을 쓸 수 없음)이고, `LimitedSwap`은 메모리 `requests`에 비례해 제한적으로 허용하며, `WorkloadControlledSwap`은 파드가 `resources.limits.swap`을 지정한 만큼만 허용합니다. 기본 설정이라면 컨테이너는 스왑의 도움을 받지 못하므로, 메모리 부족은 곧 OOM입니다.

cgroup v2에서 kubelet이 추가로 할 수 있는 메모리 제어도 있습니다. `MemoryQoS` 기능 게이트는 1.37에서 베타(기본 활성화)지만, 기본 kubelet 설정은 스로틀링도 보호도 켜지 않습니다. `memoryThrottlingFactor`가 `nil`이면 `memory.high`를 설정하지 않고, `memoryReservationPolicy` 기본값 `None`은 `memory.min`/`memory.low`를 설정하지 않습니다. 이 값을 켜면 Burstable 컨테이너에 `requests + factor × (limits - requests)`로 계산한 `memory.high`가 걸리거나, Guaranteed에 `memory.min`이 걸리는 식으로 동작합니다. 운영에서 켤 때는 문서의 주의사항도 함께 봐야 합니다. `Hard` 보호 정책은 요청 합계가 노드 용량에 가까워지면 보호되지 않은 다른 파드가 노드 전체 OOM으로 죽을 수 있다고 경고합니다.

### 2.3 limits만 적으면 requests는 limits로 채워진다

문서는 "리소스의 limit만 지정하고 request를 지정하지 않았으며 admission 단계에서 기본 request를 채우지 않았다면, Kubernetes가 limit 값을 복사해 request로 사용한다"고 설명합니다. 예를 들어 `limits.memory: 1Gi`만 적은 컨테이너는 `requests.memory: 1Gi`로 스케줄링됩니다. 스케줄러 입장에서는 노드에 1Gi가 비어 있어야 파드를 놓고, 커널 입장에서는 1Gi 한도가 걸립니다.

그래서 `limits`만 적은 파드는 requests와 limits가 같은 값이 되고, 모든 컨테이너가 CPU와 메모리 모두 그렇게 되어 있으면 QoS가 `Guaranteed`가 됩니다. 반대로 requests만 적고 limits를 적지 않으면 컨테이너에 상한이 없습니다. 이때 JVM 컨테이너는 호스트 메모리를 기준으로 힙을 계산하는 문제로 이어집니다(3.2절).

최근 버전에는 파드 단위로 자원을 정하는 `spec.resources`(Pod-level resources)가 있습니다. `PodLevelResources` 기능 게이트는 1.38에서 안정화됐고 1.32에서 처음 도입됐습니다. 파드 수준 requests와 limits가 컨테이너 수준 값보다 우선하며, 컨테이너들은 그 범위 안에서 남는 메모리를 나눠 씁니다. 사이드카가 붙은 파드처럼 컨테이너 간 메모리 사용 편차가 큰 경우에 쓸 수 있지만, 컨테이너 수준 `limits`만큼 단순하지는 않으므로 팀 규칙을 정해 두고 쓰는 편이 안전합니다.

### 2.4 QoS와 oom_score_adj: 노드가 부족할 때 누가 먼저 죽나

Pod의 QoS 등급은 requests와 limits의 관계로 정해집니다. 문서 기준으로 조건은 다음과 같습니다.

**표 2.2 QoS 등급별 조건**

| QoS | 조건 | 노드 압박 시 위치 |
|---|---|---|
| Guaranteed | 파드의 모든 컨테이너(또는 파드 수준 자원)에 CPU와 메모리 requests와 limits가 모두 0보다 크고 서로 같음 | 가장 늦게 퇴거, OOM 점수도 가장 낮음 |
| Burstable | Guaranteed 조건은 아니지만 하나 이상의 컨테이너(또는 파드)에 CPU나 메모리 request 또는 limit가 있음 | 중간 |
| BestEffort | 어떤 컨테이너에도 CPU·메모리 request와 limit가 없음 | 가장 먼저 퇴거, OOM 점수 가장 높음 |

노드 전체 메모리가 부족해 노드 OOM killer가 동작할 때는 kubelet이 컨테이너마다 정해 둔 `oom_score_adj`가 결정적입니다. Kubernetes 문서의 표는 `Guaranteed`가 -997, `BestEffort`가 1000, `Burstable`이 `min(max(2, 1000 - (1000 × memoryRequestBytes) / machineMemoryCapacityBytes), 999)`라고 적습니다. kubelet 소스(`pkg/kubelet/qos/policy.go`)도 같은 식으로 계산하며, `system-node-critical` 우선순위 파드의 컨테이너는 Guaranteed와 같은 -997을 받습니다. 커널은 프로세스의 메모리 사용 비율에 이 값을 더한 점수로 희생자를 고르므로, **요청보다 훨씬 많이 쓰는 Burstable 컨테이너가 먼저 죽습니다.**

여기서 꼭 구분해야 할 것이 노드 압박 **퇴거(eviction)** 입니다. kubelet은 `memory.available`(노드 용량에서 working set을 뺀 값, 비활성 파일 캐시는 제외)을 10초 간격으로 확인하고, 기본 하드 임계값 `memory.available<100Mi`(Linux)에 닿으면 파드를 퇴거합니다. 하드 임계값에서는 유예 시간 없이 즉시 종료하며 PodDisruptionBudget과 `terminationGracePeriodSeconds`를 지키지 않습니다. 문서는 퇴거 순서가 QoS 등급 이름이 아니라 "usage가 requests를 넘었는지, 우선순위, requests 대비 사용 비율"로 정해진다고 밝히지만, 결과적으로 BestEffort와 요청 초과 Burstable이 먼저, Guaranteed가 마지막에 갑니다.

**표 2.3 컨테이너 OOM과 노드 압박 퇴거의 차이**

| 구분 | 컨테이너 한도 OOM | 노드 압박 퇴거 | 노드 전체 OOM |
|---|---|---|---|
| 방아쇠 | 컨테이너 cgroup `memory.max` 도달 | 노드 `memory.available` 임계값 | 노드 물리 메모리 부족 |
| 판단 주체 | 커널 OOM killer | kubelet | 커널 OOM killer |
| 결과 표시 | `Reason: OOMKilled`, 종료 코드 137 | Pod `phase: Failed`, `Reason: Evicted` | 희생 컨테이너 종료 코드 137, 노드 이벤트 `SystemOOM`, 커널 로그에 전역 OOM 기록 |

### 2.5 JVM 컨테이너에서 requests와 limits가 갈리는 지점

JVM은 `requests`를 읽지 않습니다. OpenJDK의 컨테이너 지원 코드는 cgroup 파일에서 메모리 한도(`memory.max`)와 CPU 쿼터(`cpu.max`) 같은 **커널에 실제로 설정된 값**만 읽습니다. Kubernetes의 `requests`는 커널 입장에서 기본적으로 존재하지 않는 개념이고, MemoryQoS 보호 정책을 켰을 때에만 `memory.min`/`memory.low`로 내려갑니다.

그래서 `requests: 1Gi, limits: 4Gi`인 JVM 파드는 이런 의미가 됩니다.

- 스케줄러는 1Gi만 예약하고 노드에 파드를 배치합니다.
- 커널은 컨테이너에 4Gi까지 허용합니다.
- JVM은 4Gi를 기준으로 힙과 GC 스레드를 계산합니다.
- 노드가 부족해지면 이 컨테이너는 요청(1Gi)의 네 배까지 쓰고 있었으므로 `oom_score_adj`가 높게 계산되어 노드 OOM의 좋은 희생자가 됩니다.

반대로 `requests: 4Gi, limits: 8Gi`이면 노드에 4Gi를 예약해 놓고 실제로는 8Gi까지 쓸 수 있어, 한 노드에 이런 파드가 여러 개 뜨면 노드가 먼저 위험해집니다.

> `requests`는 스케줄러와 퇴거 판단의 기준이고, `limits`는 커널 cgroup의 `memory.max`이자 JVM이 힙을 계산할 때 읽는 값입니다. JVM 컨테이너에서는 두 값을 분리해서 설계하되, `limits`가 JVM의 유일한 상한이라는 점을 항상 염두에 둬야 합니다.

---

## 3. JVM은 컨테이너 한도를 어떻게 읽나

### 3.1 UseContainerSupport: JDK 10에서 기본이 되고 8u191로 백포트됐다

JDK 10 릴리스 노트의 "Java Improvements for Docker Containers" 항목은 JDK-8146115로 JVM이 컨테이너 안에서 실행 중임을 인식하고, 운영체제 전체가 아니라 **컨테이너에 할당된 CPU 수와 메모리 총량**을 읽어 설정을 계산한다고 설명합니다. 이 지원은 Linux에서 기본 활성화되고 `-XX:-UseContainerSupport`로 끌 수 있으며, CPU 수는 cpuset, cpu shares, cpu quota에서 계산하고 `-XX:ActiveProcessorCount`로 덮어쓸 수 있습니다. 같은 릴리스에서 `-XX:InitialRAMPercentage`, `-XX:MaxRAMPercentage`, `-XX:MinRAMPercentage`가 추가되어 컨테이너 메모리 대비 힙 비율을 지정할 수 있게 됐습니다.

이 기능은 JDK-8206942로 JDK 8u191에도 백포트됐습니다. 따라서 **JDK 8u191 이전 버전**이나 컨테이너 지원을 끈 JVM은 컨테이너 한도를 보지 못하고 호스트 메모리를 기준으로 힙을 잡습니다. 호스트 메모리가 큰 노드에서 1Gi 한도 파드가 기본 힙 25%를 계산하면 호스트 메모리의 25%를 힙 상한으로 잡아, 시작 직후 또는 첫 부하에서 컨테이너 한도를 넘겨 OOMKilled가 됩니다.

cgroup 버전도 확인해야 합니다. Kubernetes의 cgroup v2 문서는 cgroup v2를 완전히 지원하는 OpenJDK/HotSpot 버전으로 **jdk8u372, 11.0.16, 15 이상**을 적습니다. cgroup v2 노드에서 그보다 오래된 JDK를 쓰면 JVM이 한도를 잘못 읽거나 호스트 메모리를 기준으로 잡을 수 있습니다. 실제 설정은 다음 명령으로 확인합니다.

```bash
# JVM이 어느 컨테이너 한도로 힙과 CPU를 계산했는지 확인
java -XshowSettings:system -version

# 컨테이너 감지 과정을 로그로 확인
java -Xlog:os+container=trace -version

# 인체공학적으로 정해진 최종 값을 확인
java -XX:+PrintFlagsFinal -version | grep -E "UseContainerSupport|MaxHeapSize|MaxRAMPercentage|ActiveProcessorCount"
```

`-XshowSettings:system`은 Linux에서 호스트 또는 컨테이너 구성을 보여 주고, `-Xlog:os+container=trace`는 컨테이너 지원과 cgroup 파일 감지 과정을 추적 로그로 남깁니다. `-XX:+PrintFlagsFinal`의 `MaxHeapSize`는 `-Xmx`나 비율 옵션으로 정해진 최종 힙 상한입니다.

**표 3.1 JDK 버전과 컨테이너 메모리 인식**

| JDK | cgroup v1 한도 | cgroup v2 한도 | 비고 |
|---|---|---|---|
| JDK 8u191 미만 | 인식하지 못함 | 인식하지 못함 | 호스트 메모리 기준으로 힙 계산 |
| JDK 8u191 이상 | 인식 | 인식하지 못함(8u372 미만) | `UseContainerSupport` 기본 활성화 |
| JDK 8u372, 11.0.16, 15 이상 | 인식 | 인식 | cgroup v2 노드에서 권장 |
| JDK 10 이상 | 인식 | 15 이상에서 인식 | JDK-8146115 |

### 3.2 JVM이 읽는 값은 한도 하나다

OpenJDK의 cgroup v2 구현(`cgroupV2Subsystem_linux.cpp`)은 컨테이너 cgroup에서 `/memory.max`(한도), `/memory.current`(사용량), `/memory.peak`(최대 사용량), `/cpu.max`(CPU 쿼터), `/cpu.weight`(비중), `/memory.swap.max` 같은 파일을 읽습니다. `requests`에 해당하는 파일은 읽지 않습니다. `/memory.max`가 `max`(무제한)이거나 물리 메모리보다 크면 무제한으로 취급하고 호스트의 물리 메모리를 상한으로 씁니다.

그다음 JVM의 인체공학 계산이 이어집니다. Java SE 25 `java` 명령 문서 기준으로 정리하면 다음과 같습니다.

- `-XX:MaxRAM`: JVM이 힙을 계산할 때 쓰는 최대 가용 메모리입니다. 기본값은 **JVM 프로세스가 쓸 수 있는 최대 메모리와 128GB 중 작은 값**입니다. 컨테이너 안에서 쓸 수 있는 최대 메모리는 호스트 물리 메모리와 컨테이너 한도 중 작은 값입니다.
- `-XX:MaxRAMPercentage`: `MaxRAM` 대비 최대 힙 비율입니다. 기본값은 **25%**입니다.
- `-XX:InitialRAMPercentage`: `MaxRAM` 대비 초기 힙 비율입니다. 기본값은 **1.5625%**입니다.
- `-XX:MinRAMPercentage`: 힙이 작을 때(문서 표현으로 약 125MB) 쓰는 최대 힙 비율입니다. 기본값은 **50%**입니다.
- `-Xmx`, `-Xms`를 명시하면 그 값이 우선하며 비율 옵션은 자동 계산에 쓰이지 않습니다.

예를 들어 `limits.memory: 1Gi`이고 `-Xmx`를 지정하지 않으면 `MaxRAM`은 1Gi가 되고, 기본 25%인 약 256MiB가 최대 힙으로 잡힙니다. `-XX:MaxRAMPercentage=70.0`을 주면 약 716MiB가 됩니다(힙 정렬과 리전 크기 보정 때문에 실제 값은 조금 달라질 수 있습니다). `limits`가 없으면 `MaxRAM`은 호스트 물리 메모리(최대 128GB)가 되므로, 64GB 노드에서 `-Xmx`도 `MaxRAMPercentage`도 지정하지 않은 컨테이너는 최대 힙을 16GB로 계산합니다.

**표 3.2 JVM 메모리 관련 옵션 기본값**

| 옵션 | 기본값 | 의미 |
|---|---|---|
| `-XX:MaxRAM` | 가용 메모리와 128GB 중 작은 값 | 힙 비율 계산의 기준 메모리 |
| `-XX:MaxRAMPercentage` | 25 | `MaxRAM` 대비 최대 힙 비율 |
| `-XX:InitialRAMPercentage` | 1.5625 | `MaxRAM` 대비 초기 힙 비율 |
| `-XX:MinRAMPercentage` | 50 | 작은 힙(약 125MB)에서 쓰는 최대 힙 비율 |
| `-XX:MaxMetaspaceSize` | 제한 없음 | 클래스 메타데이터 상한 |
| `-XX:ReservedCodeCacheSize` | 240MB (TieredCompilation 끄면 48MB) | JIT 코드 캐시 최대 크기 |
| `-Xss` / `-XX:ThreadStackSize` | Linux/x64 1024KB, Linux/Aarch64 2048KB | 스레드 하나의 스택 크기 |
| `-XX:MaxDirectMemorySize` | 미지정 시 JVM이 자동 결정 | NIO 다이렉트 버퍼 상한 |
| `-XX:+HeapDumpOnOutOfMemoryError` | 꺼짐 | Java heap 고갈 시 힙 덤프 생성 |

### 3.3 힙 밖 메모리까지 같은 cgroup 한도에 들어간다

cgroup의 `memory.max`는 Java 힙만의 한도가 아닙니다. **컨테이너 안의 모든 메모리**가 같은 그릇에 들어갑니다. Java 프로세스 기준으로 힙 밖에서 눈여겨볼 항목은 다음과 같습니다.

- **Metaspace**: 클래스 메타데이터입니다. 기본은 상한이 없어서 클래스로더 누수나 잦은 동적 클래스 생성이 있으면 계속 늘어납니다. 앞선 [Java 트러블슈팅: Metaspace](https://find-marshmello.tistory.com/311)에서 다룬 대로 `-XX:MaxMetaspaceSize`는 누수 해결책이 아니라 상한 안전장치입니다.
- **코드 캐시**: JIT 컴파일 결과입니다. 기본 최대 240MB이며, 이 자체가 상한이므로 한도가 작은 컨테이너에서는 `ReservedCodeCacheSize`를 줄여 예산을 잡아야 합니다.
- **스레드 스택**: Linux/x64에서 스레드당 기본 1MB입니다. 예약은 가상 메모리로 잡히고 실제로 만진 페이지만 커밋되지만, 스레드가 200개면 최대 200MB 가까이 cgroup 메모리에 잡힐 수 있습니다. Java 21 이상의 가상 스레드는 스택 청크를 힙에 두므로 힙 예산 안에서 계산합니다.
- **다이렉트 버퍼**: NIO, Netty, 파일 매핑 등이 쓰는 네이티브 메모리입니다. `MaxDirectMemorySize`를 지정하지 않으면 JVM이 자동으로 정하므로, 다이렉트 버퍼를 많이 쓰는 애플리케이션이라면 명시 상한이 필요합니다.
- **GC 구조와 JNI**: GC의 보조 자료 구조, JNI 라이브러리, glibc 네이티브 힙, mmap 영역입니다. `NativeMemoryTracking`(NMT)으로 측정하지 않으면 보이지 않습니다.
- **메모리 기반 emptyDir**: Kubernetes 문서는 `medium: Memory`인 `emptyDir` 볼륨의 페이지가 컨테이너 메모리 사용으로 계산된다고 설명합니다. 같은 파드의 사이드카나 볼륨이 쓰는 메모리도 파드 전체와 한도 설계에 영향을 줍니다.

여기서 가장 흔한 실수가 "힙 상한 = 컨테이너 한도"로 잡는 것입니다. `limits.memory: 1Gi`에 `-Xmx1g`를 주면 Java 힙이 열심히 차는 순간 Metaspace, 스레드 스택, 코드 캐시, GC 구조가 더해져 cgroup이 한도를 넘고, JVM은 `OutOfMemoryError`를 던질 기회도 없이 커널에 `SIGKILL`을 당합니다. 반대로 기본값 25%를 그대로 두면 1Gi 한도에서 힙이 256MiB밖에 안 되어, 컨테이너 메모리 사용률은 낮은데 `java.lang.OutOfMemoryError: Java heap space`로 애플리케이션이 종료되는 다른 장애가 생깁니다.

**표 3.3 Java heap OOM과 컨테이너 OOMKilled 비교**

| 구분 | Java heap OOM | 컨테이너 OOMKilled |
|---|---|---|
| 방아쇠 | Java 힙이 `MaxHeapSize`에 도달 | cgroup `memory.max` 도달 |
| 남는 메시지 | `java.lang.OutOfMemoryError: Java heap space`와 스택 트레이스 | 보통 아무것도 없음. 로그가 중간에 끊김 |
| 종료 코드 | 보통 1 (예외로 종료) | 137 |
| 이유(reason) | 오류 로그로 판단 | `OOMKilled` |
| 힙 덤프 | `HeapDumpOnOutOfMemoryError`로 생성 가능 | 커널이 바로 죽여 생성되지 않음 |
| 1차 확인 | GC 로그, 힙 사용량, `jcmd GC.heap_info` | `describe pod`, `memory.events`, 노드 커널 로그 |

### 3.4 MaxRAMPercentage를 어떻게 잡을 것인가

문서에 정해진 정답 비율은 없습니다. 원칙은 하나입니다. **힙 상한과 힙 밖 상한의 합이 컨테이너 한도보다 작아야 하고, 그 차이가 GC 네이티브 구조와 파일 캐시, 일시적 할당을 받을 여유가 되어야 합니다.** 실무에서는 다음 순서로 정합니다.

1. 애플리케이션을 대표 부하로 돌리며 `-XX:NativeMemoryTracking=summary`를 켜고 `jcmd VM.native_memory summary`로 힙 밖 실제 사용량을 측정합니다.
2. 힙 밖 최대값(Class, Code, Thread, GC, Internal, Other, Symbol, Native Memory Tracking 합계)과 파일 캐시 여유를 더해 한도에서 뺀 값이 힙 예산입니다.
3. 그 예산을 `MaxRAM`으로 나눈 비율을 `MaxRAMPercentage`로 정합니다. 일반적으로 힙 밖 비중이 작은 서비스는 60~75% 범위에서 시작하고, 스레드가 많거나 다이렉트 버퍼, 네이티브 라이브러리를 많이 쓰면 그보다 낮춥니다.
4. Metaspace, 코드 캐시, 다이렉트 버퍼에는 명시 상한을 둬서 예측할 수 없는 증가를 막습니다.
5. 배포 후 `container_memory_working_set_bytes`와 JVM 힙 사용량을 함께 보며 여유를 검증합니다.

---

## 4. 진단 순서: OOMKilled인지, 무엇이 한도를 넘었는지

### 4.1 1단계: kubectl describe로 종료 이유 확인

가장 먼저 `kubectl describe pod`로 컨테이너의 마지막 종료 상태를 봅니다. Kubernetes 문서의 예시는 다음과 같은 형태입니다.

```text
Containers:
  order-api:
    Limits:
      cpu:         1
      memory:      1Gi
    State:         Running
      Started:     ...
    Last State:    Terminated
      Reason:      OOMKilled
      Exit Code:   137
      Started:     ...
      Finished:    ...
    Ready:          False
    Restart Count:  5
```

전체 출력을 볼 필요 없이 `jsonpath`로 핵심만 뽑아도 됩니다.

```bash
kubectl get pod order-api-7d9c8f-abcde \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}{" "}{.status.containerStatuses[0].lastState.terminated.exitCode}{" restarts="}{.status.containerStatuses[0].restartCount}{"\n"}'

kubectl get pod order-api-7d9c8f-abcde -o yaml | grep -A6 "lastState:"
```

`kubectl get pod -o yaml`에서도 `lastState.terminated.exitCode: 137`, `reason: OOMKilled`가 그대로 보입니다. 파드에 컨테이너가 여러 개면 어느 컨테이너의 상태인지 이름을 확인해야 합니다. `kubectl describe pod` 하단의 Events에서 `Killing`, `BackOff`, `Unhealthy` 같은 이벤트도 함께 봅니다. liveness probe 실패가 원인이면 `Unhealthy` 이벤트가 남고, 종료 이유는 `Error`로 찍힙니다.

### 4.2 2단계: 이전 컨테이너 로그 확인

현재 컨테이너가 아니라 죽기 전 컨테이너의 로그를 봅니다.

```bash
kubectl logs order-api-7d9c8f-abcde -c order-api --previous
kubectl logs order-api-7d9c8f-abcde -c order-api --previous --tail=200
```

`--previous`는 문서에 적힌 대로 이전에 충돌한 컨테이너의 로그를 보여 줍니다. OOMKilled라면 로그는 대개 요청 처리 문장 중간에서 뚝 끊기고, `OutOfMemoryError` 스택 트레이스는 없습니다. 반대로 `java.lang.OutOfMemoryError`와 스택 트레이스가 있다면 그것은 JVM이 예외를 던지며 종료한 것이므로 컨테이너 한도 OOM이 아니라 힙이나 Metaspace 설정 문제부터 봐야 합니다.

로그가 아예 비어 있을 수도 있습니다. 컨테이너가 시작 직후 죽었다면 `kubectl describe pod`의 `State`와 Events에서 이미지, 마운트, 명령 문제를, 이전 컨테이너가 여러 번이면 `Restart Count`와 마지막 종료 시각을 함께 봅니다. 컨테이너가 종료 메시지를 남기도록 `terminationMessagePolicy: FallbackToLogsOnError`를 쓰면 종료 로그 끝부분이 상태 메시지에 보존됩니다.

### 4.3 3단계: cgroup과 노드에서 OOM 증거 찾기

컨테이너 안의 cgroup 파일은 "정말 커널이 이 컨테이너를 OOM으로 죽였는가"를 확인하는 가장 직접적인 증거입니다. 컨테이너에 cgroup 네임스페이스가 격리되어 있으면 다음처럼 읽습니다.

```bash
kubectl exec order-api-7d9c8f-abcde -- cat /sys/fs/cgroup/memory.events
kubectl exec order-api-7d9c8f-abcde -- cat /sys/fs/cgroup/memory.max
kubectl exec order-api-7d9c8f-abcde -- cat /sys/fs/cgroup/memory.peak
kubectl exec order-api-7d9c8f-abcde -- cat /sys/fs/cgroup/memory.current
```

```text
# memory.events 출력 예시 (값은 환경마다 다릅니다)
low 0
high 0
max 12
oom 9
oom_kill 9
oom_group_kill 0

# memory.max / memory.peak / memory.current 출력 예시 (바이트)
2147483648
2147483648
1712345600
```

`oom_kill`이 0보다 크고 `memory.peak`가 `memory.max`에 닿아 있다면 커널 OOM이 실제로 일어났다는 뜻입니다. 다만 재시작된 새 컨테이너의 cgroup은 새로 만들어지므로 카운터가 0일 수 있습니다. 이때는 죽기 직전에 수집된 모니터링 지표나 노드 로그를 봐야 합니다. 컨테이너에 cgroup 네임스페이스가 격리되지 않았으면 `/sys/fs/cgroup`이 호스트 트리로 보이므로, 노드에서 파드 cgroup 경로(`kubepods` 아래 파드 UID와 컨테이너 ID)를 찾아 읽어야 합니다.

노드의 커널 로그에는 컨테이너 OOM의 흔적이 남습니다.

```bash
sudo dmesg -T | grep -i "Memory cgroup out of memory" | tail -20
sudo journalctl -k --since "1 hour ago" | grep -i "out of memory"
```

```text
# 커널 로그 형식 예시
Memory cgroup out of memory: Killed process 18432 (java) total-vm:8123456kB, anon-rss:1834000kB, file-rss:20480kB, shmem-rss:0kB, UID:1000 pgtables:15360kB oom_score_adj:999
```

여기서 `anon-rss`가 크고 `file-rss`가 작다면 익명 메모리(힙, 스택, 네이티브)가 한도를 채운 것입니다. 반대로 `file-rss`가 크면 페이지 캐시가 함께 누적된 경우이므로, 파일 캐시까지 감안해 한도를 잡아야 합니다.

지표로는 다음을 봅니다. kubelet의 OOM watcher는 cgroup OOM 킬을 컨테이너별로 세어 `container_oom_events_total` 메트릭으로 노출하고, cAdvisor는 `container_memory_working_set_bytes`, `container_memory_rss`, `container_spec_memory_limit_bytes`를 노출합니다. Kubernetes 문서도 메모리 OOM 모니터링에 `container_oom_events_total`을 보라고 안내합니다.

```promql
# 최근 1시간 동안 파드별 OOM 킬 횟수
sum by (pod) (increase(container_oom_events_total{namespace="shop", pod=~"order-api-.*"}[1h]))

# 컨테이너 working set이 한도의 90%를 넘은 비율
container_memory_working_set_bytes{namespace="shop", container="order-api"}
  / container_spec_memory_limit_bytes{namespace="shop", container="order-api"} > 0.9
```

`kubectl top pod`는 현재 사용량만 보여 주고 최대 사용량이나 OOM 횟수는 보여 주지 않으므로, 순간 최고치(peak)는 `memory.peak`나 메트릭 시계열로 확인해야 합니다.

### 4.4 4단계: JVM 안에서 무엇이 한도를 채웠는지 확인

cgroup이 OOM을 확정했다면, 다음 질문은 "힙이 컸나, 힙 밖이 컸나"입니다. 컨테이너 안에서 `jcmd`를 쓸 수 있으면(JDK가 설치된 이미지) 다음 명령으로 좁힙니다.

```bash
# 컨테이너 안에서 JVM 프로세스 ID 확인 후
jcmd 1 VM.flags
jcmd 1 GC.heap_info
jcmd 1 VM.info
jcmd 1 Thread.print | head -50
jcmd 1 GC.class_histogram | head -30
```

- `VM.flags`는 현재 적용된 VM 옵션과 값을 보여 주므로 `MaxHeapSize`, `MaxRAMPercentage`, `MaxMetaspaceSize`가 의도대로 들어갔는지 확인합니다.
- `GC.heap_info`는 Java 힙의 크기와 사용량을 보여 줍니다. 힙 사용량이 힙 상한 가까이 차 있는지, 아니면 힙은 여유 있는데 cgroup만 찼는지 가릅니다.
- `VM.info`는 JVM 환경과 상태를 요약합니다.
- `Thread.print`로 스레드 수를 확인합니다. 스레드가 수백 개면 스택 메모리도 수백 MB 예산입니다.
- `GC.class_histogram`은 힙 안 개체 분포를 보여 주며, 힙 누수 의심 시 사용합니다.

힙 밖 메모리는 NMT로 봅니다. NMT는 JVM 시작 시 `-XX:NativeMemoryTracking=summary`(또는 `detail`)를 켜야 하고, 실행 중에 다음처럼 조회합니다.

```bash
# 시작 옵션 예: -XX:NativeMemoryTracking=summary
jcmd 1 VM.native_memory summary
jcmd 1 VM.native_memory baseline
# 잠시 후
jcmd 1 VM.native_memory summary.diff
```

```text
# VM.native_memory summary 출력 형식 예시 (수치는 예시)
Native Memory Tracking:

Total: reserved=4210000KB, committed=2350000KB

-                 Java Heap (reserved=2097152KB, committed=1400000KB)
-                     Class (reserved=280000KB, committed=180000KB)
-                    Thread (reserved=120000KB, committed=120000KB)
-                      Code (reserved=130000KB, committed=90000KB)
-                        GC (reserved=210000KB, committed=190000KB)
-                  Internal (reserved=30000KB, committed=30000KB)
-                     Other (reserved=40000KB, committed=40000KB)
-                    Symbol (reserved=18000KB, committed=18000KB)
```

NMT는 추적 자체에 오버헤드가 있고 모든 할당을 잡지는 않으므로 상시 켜기보다는 재현 환경이나 진단 기간에 켜는 편이 좋습니다. `baseline`과 `summary.diff`를 쓰면 배포 후 어느 영역이 얼마나 늘었는지 비교할 수 있습니다. 힙 덤프가 필요하면 `jcmd 1 GC.heap_dump /dumps/heap.hprof`로 뜨지만, 힙이 큰 서비스에서는 덤프 동안 지연이 생기고 컨테이너 파일시스템에 공간이 없으면 실패하므로 볼륨 경로를 지정해야 합니다.

### 4.5 5단계: 증상으로 원인 가르기

**표 4.1 증상별로 먼저 볼 것**

| 증상 | 종료 코드 | reason | 1차 확인 | 흔한 원인 |
|---|---|---|---|---|
| 컨테이너 한도 OOM | 137 | OOMKilled | `memory.events`의 `oom_kill`, `memory.peak` | `-Xmx` 또는 MaxRAMPercentage 과대, 힙 밖 증가, 한도 과소 |
| Java 힙 고갈 | 1 | Error | 로그의 `OutOfMemoryError: Java heap space` | MaxRAMPercentage 기본 25%로 힙 과소, 힙 누수 |
| Metaspace 고갈 | 1 | Error | 로그의 `OutOfMemoryError: Metaspace` | MaxMetaspaceSize 미설정과 클래스로더 누수 |
| liveness probe 실패 | 137 또는 143 | Error | Events의 `Unhealthy`, probe 설정 | 기동 시간 부족, probe 타임아웃 과소, 메모리 압박 중 응답 지연 |
| 노드 압박 퇴거 | 137 | Error | `Reason: Evicted`, 노드 `MemoryPressure` | 노드 오버커밋, requests 과소, BestEffort 파드 |
| 노드 전체 OOM | 137 | OOMKilled 또는 Error | 노드 커널 로그의 `Out of memory`, 노드 이벤트 `SystemOOM`, `oom_score_adj` | 노드 메모리 부족, 요청 초과 Burstable |

> 진단 순서를 한 줄로 줄이면 이렇습니다. `describe pod`에서 `reason`과 종료 코드를 확인하고, `--previous` 로그로 Java 예외 여부를 가르고, cgroup `memory.events`와 노드 커널 로그로 커널 OOM을 확정한 뒤, `jcmd GC.heap_info`와 `VM.native_memory summary`로 힙과 힙 밖 중 무엇이 한도를 채웠는지 봅니다.

---

## 5. 설정으로 막기: YAML과 JVM 옵션

### 5.1 Deployment 리소스와 JVM 옵션 예시

아래 예시는 `limits.memory: 2Gi`인 Spring Boot 컨테이너에 힙 비율과 힙 밖 상한을 함께 지정하고, Java 힙 OOM 시 덤프를 남기도록 구성한 것입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-api
  template:
    metadata:
      labels:
        app: order-api
    spec:
      containers:
        - name: order-api
          image: registry.example.com/order-api:1.4.2
          env:
            - name: JAVA_TOOL_OPTIONS
              value: >-
                -XX:MaxRAMPercentage=60.0
                -XX:MaxMetaspaceSize=256m
                -XX:ReservedCodeCacheSize=128m
                -XX:MaxDirectMemorySize=128m
                -Xss512k
                -XX:+HeapDumpOnOutOfMemoryError
                -XX:HeapDumpPath=/dumps
                -Xlog:gc*:file=/dumps/gc.log:time,uptime:filecount=5,filesize=20M
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              cpu: "1"
              memory: 2Gi
          volumeMounts:
            - name: dumps
              mountPath: /dumps
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 5
            failureThreshold: 24
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
      volumes:
        - name: dumps
          emptyDir:
            sizeLimit: 2Gi
```

이 설정의 의미는 다음과 같습니다.

- `-Xmx`를 지정하지 않았으므로 JVM은 컨테이너 `memory.max`(2Gi)를 `MaxRAM`으로 읽고 60%인 약 1,229MiB를 최대 힙으로 잡습니다. `-Xmx`와 `MaxRAMPercentage`를 동시에 주면 `-Xmx`가 이깁니다.
- `MaxMetaspaceSize`, `ReservedCodeCacheSize`, `MaxDirectMemorySize`로 힙 밖 상한을 명시했습니다. 기본값(무제한, 240MB, 자동)은 예산을 예측하기 어렵습니다.
- `-Xss512k`는 스레드 스택을 절반으로 줄여 스레드가 많은 서비스의 예산을 아낍니다. 다만 재귀가 깊은 코드가 있다면 `StackOverflowError` 위험이 있어 부하 테스트로 확인해야 합니다.
- `HeapDumpOnOutOfMemoryError`는 문서에 적힌 대로 **Java heap 고갈로 `OutOfMemoryError`가 났을 때만** 동작합니다. 커널이 OOMKilled로 죽이면 덤프는 남지 않습니다. 또한 덤프 파일은 컨테이너가 재시작되면 사라지는 경로가 아니라 `emptyDir` 볼륨에 남겨야 하며, 볼륨 크기(`sizeLimit`)를 덤프 크기보다 크게 잡아야 합니다.
- `startupProbe`를 두면 JVM 기동이 느린 동안 liveness probe가 컨테이너를 죽이는 일을 막습니다. liveness probe는 메모리 감시용이 아닙니다. 메모리 압박으로 응답이 느려질 때 liveness가 먼저 컨테이너를 재시작하면 종료 코드 137과 `Error`가 남아 OOM 진단을 흐립니다.

### 5.2 2Gi 한도에서 예산 계산하기

**표 5.1 `limits.memory: 2Gi`(2,048MiB) 예산 예시**

| 항목 | 설정 | 최대 예산 |
|---|---|---|
| Java 힙 | `MaxRAMPercentage=60.0` | 약 1,229MiB |
| Metaspace | `MaxMetaspaceSize=256m` | 256MiB |
| 코드 캐시 | `ReservedCodeCacheSize=128m` | 128MiB |
| 다이렉트 버퍼 | `MaxDirectMemorySize=128m` | 128MiB |
| 스레드 스택 | `-Xss512k`, 200개 가정 | 약 100MiB |
| GC 네이티브, glibc, 기타 | 별도 상한 없음 | 약 207MiB (2,048MiB에서 위 합계를 뺀 값) |

표의 값은 모든 상한이 동시에 꽉 찬 최악의 경우를 가정한 계산입니다. 실제 사용량은 NMT로 측정해서 표를 갱신하는 것이 좋습니다. 중요한 것은 **합계가 한도보다 작고, 남는 여유가 GC 네이티브와 파일 캐시를 받을 수 있어야 한다**는 점입니다. 여유가 거의 없으면 평상시에는 문제없다가 트래픽이 몰릴 때 OOMKilled가 납니다.

### 5.3 requests와 limits를 정하는 기준

- `requests.memory`는 정상 부하에서의 working set을 기준으로 잡습니다. 스케줄러가 이 값을 합산해 노드에 파드를 배치하고, 이 값보다 훨씬 많이 쓰는 Burstable 파드는 노드 OOM의 첫 희생자가 됩니다.
- `limits.memory`는 피크 사용량에 힙 밖 여유와 파일 캐시 여유를 더한 값으로 잡습니다. `limits`를 아예 두지 않으면 컨테이너는 노드 메모리를 다 쓸 수 있고, JVM은 호스트 메모리로 힙을 계산하므로 JVM 컨테이너에는 메모리 한도를 반드시 둡니다.
- requests와 limits를 같게 두면 Guaranteed가 되어 노드 압박에서 가장 늦게 밀리지만, 노드에 예약되는 메모리도 그만큼 커집니다. 결제, 주문처럼 중요한 서비스에만 선택적으로 쓰는 편이 좋습니다.
- `limits`를 바꾸면 JVM 힙 상한도 함께 바뀝니다. JVM은 시작 시점에 읽은 한도로 힙 상한을 정하므로, `InPlacePodVerticalScaling`(1.35 안정)으로 파드를 재시작하지 않고 메모리 한도만 늘려도 실행 중인 JVM의 힙 상한은 그대로입니다. 한도를 바꿨다면 파드를 재시작해 새 한도를 읽게 해야 합니다.
- 메모리 스왑은 기본 `NoSwap`을 유지합니다. 스왑을 허용하면 OOM이 늦어지는 대신 지연이 급격히 나빠지고 진단이 어려워집니다.

### 5.4 모니터링과 알림

설정을 바꾼 뒤에는 같은 문제가 다시 생기지 않도록 지표를 겁니다.

- `container_oom_events_total` 증가는 즉시 알림으로 보냅니다. 0보다 크면 이미 OOM이 발생한 것입니다.
- `container_memory_working_set_bytes / container_spec_memory_limit_bytes`를 파드별로 보고 80~85% 이상이 일정 시간 지속되면 경고합니다. 순간 최고치는 `memory.peak`나 메트릭 시계열의 최대값으로 확인합니다.
- JVM 지표(`jvm.memory.used`/`jvm.memory.max`의 힙과 Metaspace, `jvm.buffer.memory.used`, `jvm.threads.live`)를 함께 봅니다. cgroup 사용률은 높은데 힙 사용률이 낮다면 힙 밖 메모리나 파일 캐시가 원인입니다.
- GC 로그를 볼륨에 남기면(`-Xlog:gc*`) OOM 직전의 stop-the-world와 힙 회수 패턴을 사후에 확인할 수 있습니다. 로그 파일 크기 상한과 로테이션을 정해 두지 않으면 그 자체가 디스크와 메모리 압박이 됩니다.

> 설정을 바꿀 때는 한 번에 한 가지씩 바꾸고, 배포 후 working set과 OOM 이벤트를 최소 며칠 관찰하세요. `limits`만 키우면 다른 파드나 노드로 문제가 옮겨 갈 뿐입니다.

---

## 6. 자주 겪는 함정과 정리

### 6.1 자주 겪는 함정

1. **137만 보고 OOM으로 단정하는 것**: liveness probe 실패나 유예 시간 초과로 kubelet이 `SIGKILL`을 보내도 137이 남습니다. `reason`이 `OOMKilled`인지 `Error`인지 확인합니다.
2. **`-Xmx`를 컨테이너 한도와 같게 주는 것**: Metaspace, 스레드 스택, 코드 캐시, GC 구조가 더해져 커널 OOMKilled가 납니다. `HeapDumpOnOutOfMemoryError`도 동작하지 않습니다.
3. **기본 `MaxRAMPercentage` 25%를 그대로 두는 것**: 1Gi 한도에서 힙이 약 256MiB로 묶여 컨테이너 메모리는 남는데 Java heap OOM이 납니다.
4. **`limits` 없이 requests만 주는 것**: JVM이 호스트 메모리로 힙을 계산하고, 컨테이너는 노드 메모리를 다 쓸 수 있어 노드 전체를 위험하게 만듭니다.
5. **오래된 JDK를 cgroup v2 노드에서 쓰는 것**: JDK 8u372, 11.0.16, 15 미만은 cgroup v2 한도를 읽지 못합니다. `-XshowSettings:system`과 `-Xlog:os+container=trace`로 실제 인식 값을 확인합니다.
6. **probe와 메모리 설정을 함께 바꾸는 것**: 메모리 압박으로 응답이 느려질 때 liveness가 재시작을 부르면 OOM과 probe 실패가 뒤섞여 원인이 흐려집니다. `startupProbe`를 두고 liveness 임계값을 여유 있게 잡습니다.
7. **노드 압박 퇴거와 컨테이너 OOM을 섞는 것**: `Reason: Evicted`와 노드 `MemoryPressure`는 kubelet의 퇴거이고, `Reason: OOMKilled`와 `memory.events`의 `oom_kill`은 커널 OOM입니다. 대응 방법이 다릅니다.
8. **메모리 기반 `emptyDir`을 잊는 것**: `medium: Memory` 볼륨의 사용량은 컨테이너 메모리로 계산되므로, 같은 파드의 볼륨이나 사이드카가 한도를 먼저 채울 수 있습니다.

### 6.2 정리

- 종료 코드 137은 `SIGKILL` 종료를 뜻하고, OOM 여부는 `reason: OOMKilled`와 cgroup `memory.events`의 `oom_kill`, 노드 커널 로그로 확정합니다.
- `CrashLoopBackOff`는 원인이 아니라 10초에서 300초까지 늘어나는 재시작 백오프 대기 상태입니다. 원인은 `lastState.terminated`와 이전 로그에 있습니다.
- `requests`는 스케줄링과 퇴거·`oom_score_adj` 계산의 기준이고, `limits`는 커널 cgroup의 `memory.max`가 되어 OOM을 부릅니다. limits만 적으면 requests는 limits로 채워집니다.
- cgroup v2에서 한도는 `memory.max`, 사건은 `memory.events`, 최고 사용량은 `memory.peak`이며, cgroup v1은 1.35에서 Deprecated, kubelet의 `failCgroupV1` 기본값은 `true`입니다.
- JVM은 JDK 10(8u191 백포트)부터 컨테이너 한도를 읽고, cgroup v2는 8u372, 11.0.16, 15 이상에서 읽습니다. JVM이 읽는 값은 `memory.max` 하나이고 `requests`는 보지 않습니다.
- 기본 `MaxRAMPercentage`는 25%이므로 작은 한도에서는 힙이 부족해지고, 100%에 가깝게 잡으면 힙 밖 메모리 때문에 OOMKilled가 납니다. 힙 밖 상한을 명시하고 NMT로 측정해 예산을 정합니다.
- 진단은 `describe pod`, `logs --previous`, cgroup `memory.events`와 커널 로그, `jcmd GC.heap_info`와 `VM.native_memory summary` 순으로 좁히고, 막는 것은 리소스 예산과 JVM 옵션, probe를 함께 조정하는 일입니다.

### 참고 문서

- Kubernetes, Resource Management for Pods and Containers: `https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/`
- Kubernetes, Pod Quality of Service Classes (Memory QoS with cgroup v2 포함): `https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/`
- Kubernetes, Pod Lifecycle (restartPolicy, 재시작 백오프): `https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/`
- Kubernetes, Node-pressure Eviction (oom_score_adj 표, memory.available, 퇴거 순서): `https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/`
- Kubernetes, About cgroup v2 (요구 사항, cgroup v1 Deprecated, JDK 버전): `https://kubernetes.io/docs/concepts/architecture/cgroups/`
- Kubernetes, Assign Memory Resources to Containers and Pods (OOMKilled와 exitCode 137 예시): `https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/`
- Kubernetes, Debug Running Pods (`kubectl logs --previous`): `https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/`
- Kubernetes, Determine the Reason for Pod Failure (termination message): `https://kubernetes.io/docs/tasks/debug/debug-application/determine-reason-pod-failure/`
- Kubernetes, Kubelet Configuration v1beta1 (`failCgroupV1`, `memorySwap.swapBehavior`, `crashLoopBackOff.maxContainerRestartPeriod`, `memoryThrottlingFactor`, `memoryReservationPolicy`): `https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/`
- Kubernetes, Feature Gates (`MemoryQoS`, `NodeSwap`, `KubeletCrashLoopBackOffMax`, `PodLevelResources`, `InPlacePodVerticalScaling`): `https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/`
- Kubernetes 소스, `pkg/kubelet/qos/policy.go` (oom_score_adj 계산): `https://github.com/kubernetes/kubernetes/blob/master/pkg/kubelet/qos/policy.go`
- Kubernetes 소스, `pkg/kubelet/oom/oom_watcher_linux.go`와 `oom_counter.go` (SystemOOM 이벤트, container_oom_events_total): `https://github.com/kubernetes/kubernetes/tree/master/pkg/kubelet/oom`
- Kubernetes CRI API 정의, `api.proto` (ContainerStatus reason과 OOMKilled): `https://github.com/kubernetes/kubernetes/blob/master/staging/src/k8s.io/cri-api/pkg/apis/runtime/v1/api.proto`
- containerd 소스, `internal/cri/server/helpers.go` (Completed, Error, OOMKilled): `https://github.com/containerd/containerd/blob/main/internal/cri/server/helpers.go`
- cAdvisor, Prometheus metrics (`container_memory_working_set_bytes`, `container_spec_memory_limit_bytes`, `container_oom_events_total`): `https://github.com/google/cadvisor/blob/master/lib/metrics/prometheus.go`
- Linux kernel, Control Group v2 (memory.max, memory.high, memory.peak, memory.events, memory.oom.group): `https://docs.kernel.org/admin-guide/cgroup-v2.html`
- Oracle JDK 10 Release Notes, Java Improvements for Docker Containers (JDK-8146115, JDK-8186248): `https://www.oracle.com/java/technologies/javase/10-relnote-issues.html`
- OpenJDK, JDK-8206942 (UseContainerSupport 8u191 백포트): `https://bugs.openjdk.org/browse/JDK-8206942`
- OpenJDK, JDK-8146115 (Improve docker container detection and resource configuration usage): `https://bugs.openjdk.org/browse/JDK-8146115`
- Java SE 25 `java` Command (`MaxRAM`, `MaxRAMPercentage`, `InitialRAMPercentage`, `MinRAMPercentage`, `MaxMetaspaceSize`, `ReservedCodeCacheSize`, `MaxDirectMemorySize`, `ThreadStackSize`, `HeapDumpOnOutOfMemoryError`, `NativeMemoryTracking`, `UseContainerSupport`, `ActiveProcessorCount`, `XshowSettings:system`): `https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html`
- Java SE 25 `jcmd` Command (`VM.flags`, `VM.info`, `GC.heap_info`, `GC.class_histogram`, `GC.heap_dump`, `Thread.print`, `VM.native_memory`): `https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html`
- OpenJDK 소스, `src/hotspot/os/linux/osContainer_linux.cpp`: `https://github.com/openjdk/jdk/blob/master/src/hotspot/os/linux/osContainer_linux.cpp`
- OpenJDK 소스, `src/hotspot/os/linux/cgroupV2Subsystem_linux.cpp`: `https://github.com/openjdk/jdk/blob/master/src/hotspot/os/linux/cgroupV2Subsystem_linux.cpp`
- 관련 글: K8s 심화 Graceful Shutdown과 preStop 훅: `https://find-marshmello.tistory.com/306`
- 관련 글: Kafka 컨슈머 max.poll.interval.ms 초과와 리밸런싱 폭풍: `https://find-marshmello.tistory.com/312`
- 관련 글: Java 트러블슈팅 OutOfMemoryError: Metaspace: `https://find-marshmello.tistory.com/311`
- 관련 글: Java 심화 Java 24 Virtual Thread(JEP 491): `https://find-marshmello.tistory.com/304`
