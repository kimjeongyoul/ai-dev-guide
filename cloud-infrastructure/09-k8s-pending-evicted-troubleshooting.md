# [K8s 심화] 파드 Pending(FailedScheduling)·Evicted 진단: taints/tolerations, nodeAffinity, ephemeral-storage 압박 점검

파드는 오랫동안 Pending에 머물러 있는데 이벤트에는 "0/3 nodes are available"만 보이고, 어느 날 갑자기 Running이던 파드가 Evicted로 사라집니다. 두 증상 모두 "파드가 노드에서 돌지 못한다"로 보이지만 판단하는 주체가 다릅니다. Pending은 스케줄러가 조건에 맞는 노드를 고르지 못한 상태이고, Evicted는 이미 노드에 올라간 파드를 kubelet이 자원 압박 때문에 내쫓은 결과입니다.

본 아티클에서는 FailedScheduling 이벤트 메시지의 구조, taints/tolerations와 nodeAffinity가 스케줄링을 막는 방식, ephemeral-storage 압박과 로컬 limit 초과가 Evicted를 만드는 경로를 Kubernetes v1.38 공식 문서와 release-1.38 소스 기준으로 분석합니다.

> 이 글의 근거는 2027-01-02에 확인한 Kubernetes 공식 문서(v1.38)와 `release-1.38` 태그 소스 코드입니다. 필자가 별도 클러스터에서 장애를 재현하거나 부하를 측정한 결과는 아니며, 본문의 명령 출력과 이벤트 메시지는 형식을 설명하기 위한 예시입니다.

## 1. Pending과 Evicted는 서로 다른 실패다

### 1.1 누가 판단하는가부터 다르다

파드의 `status.phase`가 `Pending`이라는 것은 API 서버가 파드를 받아들였지만 컨테이너가 아직 준비되지 않았다는 뜻입니다. 공식 문서는 이 구간에 스케줄링 대기 시간과 이미지 다운로드 시간이 모두 포함된다고 설명합니다. 이 글에서 다루는 것은 그중 **노드가 정해지지 않아 노드 이름이 비어 있는 Pending**입니다.

이 상태를 만드는 것은 kube-scheduler입니다. 스케줄러는 새 파드를 발견하면 Filter 단계에서 각 노드를 걸러내고, 남은 노드가 없으면 파드를 `PodScheduled=False`, reason `Unschedulable`로 두고 `Warning FailedScheduling` 이벤트를 남깁니다. 파드의 `spec.nodeName`은 비어 있고, 그래서 `kubectl get pod -o wide`에서 NODE 열이 `<none>`으로 보입니다.

반대로 `Evicted`는 스케줄러가 아니라 해당 노드의 kubelet eviction manager가 붙이는 결과입니다. 노드의 메모리나 디스크가 임계치 아래로 내려가거나, 컨테이너가 선언한 로컬 저장소 limit을 넘으면 kubelet이 파드를 종료하면서 `status.phase`를 `Failed`, `status.reason`을 `Evicted`, `status.message`를 원인 문장으로 기록합니다. 파드는 이미 노드에 배치되어 있었으므로 이 시점의 `PodScheduled` 조건은 대체로 `True`로 남아 있습니다.

| 구분 | Pending(FailedScheduling) | Evicted |
|---|---|---|
| 판단 주체 | kube-scheduler | 노드의 kubelet |
| 파드 상태 | Phase Pending, 노드 미배정 | Phase Failed, Reason Evicted |
| 핵심 조건 | `PodScheduled=False` | `DisruptionTarget=True` |
| 이벤트 | Warning FailedScheduling | Warning Evicted |
| 대표 원인 | taint, affinity, 자원 부족 | 디스크/메모리 압박, 로컬 limit 초과 |

### 1.2 Evicted처럼 보이지만 다른 경로인 경우

장애 대응에서 가장 흔한 혼동은 "파드가 사라졌다"는 사실만 보고 원인을 하나로 묶는 것입니다. kubelet의 node-pressure eviction과 다음 세 가지는 기록이 남는 방식이 다릅니다.

1. **NoExecute taint에 의한 삭제**: 노드가 NotReady나 Unreachable이 되면 컨트롤 플레인이 `node.kubernetes.io/not-ready` 또는 `node.kubernetes.io/unreachable` taint를 `NoExecute`로 붙입니다. 이를 견디지 못하는 파드는 taint를 붙인 뒤(정확히는 tolerationSeconds가 지난 뒤) taint-eviction-controller가 파드를 삭제합니다. 이때 파드에는 `DisruptionTarget=True`, reason `DeletionByTaintManager`, message "Taint manager: deleting due to NoExecute taint" 조건이 붙고 파드 객체가 삭제됩니다. `status.reason=Evicted`가 붙는 kubelet 축출과는 다른 경로입니다.
2. **API-initiated eviction**: `kubectl drain`이나 `pods/<name>/eviction` 서브리소스 호출은 PodDisruptionBudget과 `terminationGracePeriodSeconds`를 존중하는 정상 종료 절차입니다. kubelet의 node-pressure eviction은 이 둘을 모두 무시합니다.
3. **스케줄러 선점(preemption)**: 우선순위가 높은 파드를 위해 낮은 우선순위 파드를 내보내는 것도 "축출"로 불리지만, 이때 낮은 우선순위 파드에는 `DisruptionTarget=True`, reason `PreemptionByScheduler`가 붙습니다.

이 차이를 알아 두면 "Evicted 파드"를 만났을 때 kubelet 축출인지, 노드 장애로 인한 taint 삭제인지, 배포 도구의 drain인지 첫 단계에서 갈라낼 수 있습니다.

> Kubernetes v1.38에는 kubelet 축출이나 API-initiated eviction과 별개로, 요청자와 응답자가 조율해 파드를 비우는 `EvictionRequest` API가 Alpha(`EvictionRequestAPI` feature gate, 기본 비활성)로 추가됐습니다. 이 글의 Evicted 진단 범위에는 포함되지 않지만, drain 도구가 쓰는 기존 경로와는 다르다는 점은 기억해 둘 만합니다.

---

## 2. FailedScheduling 이벤트 메시지 해부

### 2.1 "0/N nodes are available"이 만들어지는 구조

kube-scheduler의 Scheduling Framework는 파드 하나를 배치할 때 Filter 단계에서 모든 노드에 플러그인 검사를 적용합니다. 통과한 노드가 하나도 없으면 PostFilter(기본 플러그인은 선점)가 실행되고, 그 결과까지 합쳐 하나의 오류 문자열이 만들어집니다. `pkg/scheduler/framework/types.go`의 `FitError.Error()`는 이 문자열을 다음 순서로 조립합니다.

1. `0/<전체 노드 수> nodes are available:` 머리말
2. PreFilter에서 거절됐다면 그 메시지
3. PreFilter를 통과했다면, 노드별 거절 사유를 같은 문장끼리 묶어 "개수 + 사유" 형태로 정렬해 쉼표로 연결
4. PostFilter 메시지(선점 결과). 기본 선점 플러그인은 메시지 앞에 `preemption: `을 붙입니다.

그래서 실제 이벤트는 다음 같은 모양이 됩니다.

```text
Warning  FailedScheduling  12s (x4 over 3m)  default-scheduler

0/4 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu, 1 node(s) didn't match Pod's node affinity/selector. preemption: 0/4 nodes are available: 1 No preemption victims found for incoming pod, 3 Preemption is not helpful for scheduling.
```

읽는 순서는 간단합니다. 앞부분에서 "몇 개 노드가 어떤 이유로 거절됐는지"를 보고, `preemption:` 뒤에서 "선점으로도 뚫리지 않는 이유"를 봅니다. 사유별 개수를 보면 어느 조건이 지배적인지 바로 드러납니다. 위 예시라면 4개 노드 중 2개는 CPU가 부족하고, 1개는 taint, 1개는 nodeAffinity가 원인입니다.

이 문자열은 같은 내용이 두 곳에 기록됩니다. 하나는 이벤트(`kubectl describe pod`의 Events, `kubectl get events`), 다른 하나는 파드 상태의 `PodScheduled` 조건 메시지입니다. 이벤트는 kubelet/스케줄러가 파드당 반복 발생시키는 항목이라 `--field-selector`로 좁혀 보는 편이 빠릅니다.

```bash
# 파드의 스케줄링 조건과 메시지만 뽑기
kubectl get pod my-pod -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].reason}{"\n"}{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'

# 해당 파드 관련 이벤트를 시간순으로
kubectl get events --field-selector involvedObject.name=my-pod --sort-by=.lastTimestamp
```

### 2.2 문구별 의미 대응표

문구는 스케줄러 플러그인이 반환하는 상태 메시지입니다. release-1.38 소스에서 확인한 대표 문구는 다음과 같습니다.

| 메시지 조각 | 의미 | 확인할 것 |
|---|---|---|
| `were unschedulable` | 노드가 cordon 상태 | `spec.unschedulable`, `uncordon` |
| `untolerated taint(s)` | 용인하지 않은 taint 존재 | 노드 taint, 파드 tolerations |
| `didn't match Pod's node affinity/selector` | nodeAffinity 또는 nodeSelector 불일치 | 노드 라벨, 선택자 |
| `Insufficient cpu` | CPU requests 합이 여유분 초과 | 노드 Allocatable, 기존 requests |
| `Insufficient memory` | 메모리 requests 합이 여유분 초과 | 노드 Allocatable, 기존 requests |
| `Insufficient ephemeral-storage` | 로컬 저장소 requests 초과 | 노드 Allocatable, ephemeral-storage requests |
| `Too many pods` | 노드의 최대 파드 수 도달 | `maxPods`, `podsPerCore` |
| `didn't have free ports` | hostPort 충돌 | 파드 hostPort, DaemonSet 여부 |
| `didn't match pod topology spread constraints` | 토폴로지 분산 제약 불충족 | spread 제약, 토폴로지 라벨 |
| `didn't match PersistentVolume's node affinity` | PV 노드 친화성 불일치 | PV `nodeAffinity`, zone 라벨 |
| `didn't find available persistent volumes to bind` | 바인딩 가능한 PV 없음 | PVC, StorageClass, 용량 |
| `exceed max volume count` | 노드당 볼륨 수 한도 | CSI 드라이버 한도 |
| `unbound immediate PersistentVolumeClaims` | 즉시 바인딩 PVC 미바인딩 | PVC 상태, 프로비저너 로그 |

한 가지 덧붙이면, 이 문구들은 모두 Filter 단계의 플러그인 이름과 함께 이해하면 빠릅니다. `NodeUnschedulable`, `TaintToleration`, `NodeAffinity`, `NodeResourcesFit`, `NodePorts`, `PodTopologySpread`, `VolumeBinding`이 대표적입니다. 스케줄러 프로파일에서 플러그인을 끄거나 설정을 바꾼 클러스터라면 문구가 달라질 수 있습니다.

### 2.3 Kubernetes 1.34에서 taint 문구가 바뀌었다

예전 클러스터에서 taint 문제로 Pending이 되면 이벤트에 어떤 taint가 걸렸는지가 그대로 찍혔습니다. 예를 들어 `node(s) had untolerated taint {dedicated: gpu}`처럼 키와 값이 함께 나왔습니다. 그래서 "이벤트에 나온 키만 tolerations에 추가하면 된다"는 대응이 통했습니다.

release-1.33 소스의 `taint_toleration.go`는 `fmt.Sprintf("node(s) had untolerated taint {%s: %s}", taint.Key, taint.Value)`로 메시지를 만들지만, release-1.34 소스부터는 `"node(s) had untolerated taint(s)"`라는 고정 문구를 반환합니다. release-1.35, 1.36, 1.37, 1.38 소스에서도 같은 고정 문구입니다.

그래서 1.34 이상 클러스터에서는 taint 진단을 이벤트만 보고 끝낼 수 없습니다. 이벤트는 "taint 때문에 거절됐다"까지만 알려 주고, 어느 노드의 어떤 taint인지는 직접 대조해야 합니다. 노드의 `spec.taints`와 파드의 `spec.tolerations`를 꺼내 비교하는 명령이 기본기가 됩니다.

```bash
# 노드별 taint와 cordon 여부, 주요 조건을 한눈에
kubectl get nodes -o custom-columns='NAME:.metadata.name,UNSCHEDULABLE:.spec.unschedulable,TAINTS:.spec.taints[*].key,READY:.status.conditions[?(@.type=="Ready")].status'

# 특정 파드의 tolerations
kubectl get pod my-pod -o jsonpath='{.spec.tolerations}{"\n"}'

# 특정 노드의 taint 전체(값과 effect까지)
kubectl get node node-1 -o jsonpath='{.spec.taints}{"\n"}'
```

### 2.4 이벤트 메시지는 1,024바이트에서 잘린다

노드가 많고 거절 사유가 다양한 클러스터에서는 `0/N nodes are available: ...` 문장이 길어집니다. `pkg/scheduler/schedule_one.go`는 이벤트를 기록할 때 `truncateMessage()`로 1,024바이트를 넘는 부분을 `" ..."`로 잘라 냅니다. 반면 파드의 `PodScheduled` 조건 메시지에는 잘리지 않은 원문이 들어갑니다. 이벤트의 문장이 `...`로 끝나거나 뒤쪽 사유가 안 보인다면 파드 조건 메시지나 스케줄러 로그를 봐야 합니다.

또 하나, 스케줄러는 실패한 파드를 즉시 다시 평가하지 않고 이벤트 큐와 백오프를 거쳐 재시도합니다. 그래서 이벤트의 `(x4 over 3m)` 같은 반복 횟수는 "같은 이유로 여러 번 시도했지만 상태가 바뀌지 않았다"는 신호로 읽으면 됩니다.

---

## 3. taints와 tolerations 점검

### 3.1 taint 세 가지 effect와 toleration 매칭 규칙

taint는 노드에 붙이는 "이 파드는 받지 않는다"는 표지이고, toleration은 파드에 붙이는 "이 표지는 견딘다"는 선언입니다. `kubectl taint` 문서의 표현을 빌리면 taint는 `key=value:effect` 형식이고, effect는 `NoSchedule`, `PreferNoSchedule`, `NoExecute` 중 하나입니다.

- `NoSchedule`: 매칭되는 toleration이 없는 새 파드를 이 노드에 배치하지 않습니다. 이미 도는 파드는 그대로 둡니다.
- `PreferNoSchedule`: 소프트 버전입니다. 스케줄러가 피하려고 노력하지만 다른 선택지가 없으면 배치합니다. 즉 Pending의 직접 원인이 되지는 않습니다.
- `NoExecute`: 이미 도는 파드에 영향을 줍니다. toleration이 없으면 즉시, `tolerationSeconds`를 지정했으면 그 시간이 지난 뒤 노드에서 내보냅니다. 새 파드도 toleration이 없으면 배치되지 않습니다.

toleration 매칭은 key와 effect가 같고, operator가 `Exists`이면 값과 무관하게, `Equal`(기본값)이면 값까지 같아야 성립합니다. 특수한 경우가 두 가지 있습니다. key가 비어 있으면 operator가 반드시 `Exists`여야 하고, 이때는 effect만 같으면 모든 key와 값을 매칭합니다. effect를 비워 두면 같은 key의 모든 effect를 매칭합니다.

여러 taint가 붙은 노드에서는 toleration이 매칭되는 taint를 지우고 남은 것만 적용합니다. 남은 taint 중 `NoSchedule`이 하나라도 있으면 배치되지 않고, `NoSchedule`은 없지만 `PreferNoSchedule`이 남아 있으면 가능한 한 피하며, `NoExecute`가 남아 있으면 도는 파드는 내보내지고 새 파드는 배치되지 않습니다.

v1.35에서 Alpha로 들어온 `TaintTolerationComparisonOperators` feature gate를 켜면 `Gt`, `Lt` 같은 숫자 비교 operator도 쓸 수 있습니다. taint 값과 toleration 값을 모두 정수로 해석할 수 있어야 매칭되며, 기본값은 꺼져 있습니다.

### 3.2 toleration은 허가증이지 예약표가 아니다

초보자가 가장 자주 밟는 함정은 "toleration을 붙였으니 그 노드에 간다"고 기대하는 것입니다. toleration은 "이 노드의 taint를 견딜 수 있다"는 조건일 뿐이고, 스케줄러는 다른 조건(자원, affinity, 포트, 볼륨)과 점수를 함께 봅니다. toleration만 붙인 파드는 taint가 없는 일반 노드에도, taint가 있는 전용 노드에도 갈 수 있습니다.

공식 문서가 권하는 전용 노드 패턴은 두 가지를 함께 쓰는 것입니다. 노드에 `dedicated=groupName:NoSchedule` taint를 붙이고, 같은 노드에 `dedicated=groupName` 라벨도 붙인 뒤, 파드에는 toleration과 함께 `nodeAffinity`로 그 라벨을 요구하는 것입니다. toleration은 "전용 노드에 갈 수 있음"을, nodeAffinity는 "그 노드에만 감"을 담당합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-inference
spec:
  tolerations:
    - key: "nvidia.com/gpu"
      operator: "Exists"
      effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: accelerator
                operator: In
                values:
                  - "a100"
  containers:
    - name: server
      image: example.com/inference:1.0
```

위 파드는 GPU taint가 붙은 노드 중 `accelerator=a100` 라벨이 있는 노드에만 배치됩니다. toleration이 있어도 `accelerator` 라벨이 없으면 `didn't match Pod's node affinity/selector`로 거절됩니다.

### 3.3 노드가 스스로 붙이는 기본 taint

클러스터를 직접 만들지 않아도 노드에는 기본 taint가 붙습니다. 공식 문서가 나열하는 컨트롤 플레인 자동 taint는 다음과 같습니다.

| taint key | 붙는 조건 | 기본 effect |
|---|---|---|
| `node.kubernetes.io/not-ready` | Ready 조건이 False | NoExecute |
| `node.kubernetes.io/unreachable` | Ready 조건이 Unknown | NoExecute |
| `node.kubernetes.io/memory-pressure` | MemoryPressure 조건 활성 | NoSchedule |
| `node.kubernetes.io/disk-pressure` | DiskPressure 조건 활성 | NoSchedule |
| `node.kubernetes.io/pid-pressure` | PIDPressure 조건 활성 | NoSchedule |
| `node.kubernetes.io/network-unavailable` | 노드 네트워크 미설정 | NoSchedule |
| `node.kubernetes.io/unschedulable` | 노드가 unschedulable로 표시 | NoSchedule |
| `node.cloudprovider.kubernetes.io/uninitialized` | 외부 클라우드 프로바이더 초기화 전 | NoSchedule |

핵심은 스케줄러가 노드 조건(conditions)을 직접 보지 않고 **taint를 본다**는 점입니다. 공식 문서는 "The scheduler checks taints, not node conditions"라고 못 박습니다. 그래서 노드에 DiskPressure 조건이 켜지면 컨트롤 플레인이 `disk-pressure`를 `NoSchedule`로 붙이고, 그 순간부터 새 파드는 그 노드를 후보에서 제외됩니다.

여기에 자동 toleration 규칙이 겹칩니다. Kubernetes는 파드에 `not-ready`와 `unreachable`에 대한 toleration을 `tolerationSeconds=300`으로 자동 추가합니다(사용자나 컨트롤러가 명시하지 않은 경우). 그래서 노드 장애 후 파드가 바로 삭제되지 않고 5분가량 남아 있습니다. DaemonSet 파드는 `unreachable`과 `not-ready`에 대해 tolerationSeconds 없이 toleration이 붙어 아예 내보내지지 않습니다. DaemonSet 컨트롤러는 `memory-pressure`, `disk-pressure`, `pid-pressure`, `unschedulable`, 호스트 네트워크일 때 `network-unavailable`에 대한 `NoSchedule` toleration도 자동으로 붙입니다.

또 하나, BestEffort가 아닌 QoS 파드(Guaranteed, Burstable)에는 `memory-pressure`에 대한 toleration이 자동으로 붙습니다. 메모리 압박 중에도 이 클래스의 파드는 새로 배치될 수 있고, BestEffort 파드만 거절됩니다. "노드에 MemoryPressure가 떴는데 어떤 파드는 왜 아직 Pending인가"를 판단할 때 이 규칙이 기준이 됩니다.

### 3.4 노드 압박 taint가 Pending과 Evicted를 동시에 만든다

DiskPressure가 발생한 노드를 떠올려 보면 Pending과 Evicted가 같은 뿌리에서 나온다는 것이 분명해집니다. 노드의 `nodefs.available`이 evictionHard 임계치 아래로 떨어지면 kubelet이 노드 조건에 DiskPressure를 켜고, 컨트롤 플레인이 `node.kubernetes.io/disk-pressure:NoSchedule` taint를 붙입니다. 그 순간부터 toleration이 없는 새 파드는 이 노드에 배치되지 않습니다(Pending, `untolerated taint(s)`). 동시에 kubelet은 이미 도는 파드를 순위대로 축출합니다(Evicted). 두 증상이 함께 보인다면 먼저 노드 조건과 taint를 봐야 합니다.

### 3.5 자주 나는 실수와 점검 명령

taint/toleration에서 반복되는 실수는 다음과 같습니다.

1. **effect 불일치**: 노드에는 같은 key가 `NoSchedule`과 `NoExecute`로 함께 붙어 있는데 toleration은 하나만 건 경우입니다. 공식 문서의 예시처럼 taint 두 개 중 하나만 견디면 노드에 배치되지 않습니다.
2. **operator와 값 불일치**: `operator: Exists`인데 `value`를 적어 두거나, `Equal`인데 값의 대소문자나 하이픈이 다른 경우입니다. `Exists`는 값을 보지 않지만, `Equal`은 정확히 비교합니다.
3. **key 오타와 도메인 접두사**: 도메인이 붙은 taint(`example.com/gpu:NoSchedule`)의 key는 도메인까지 포함해 모두 적어야 하고, value가 없는 taint는 toleration에서 `key: dedicated`, `operator: Exists`, `effect: NoSchedule`로 매칭합니다.
4. **컨트롤 플레인 노드**: 관리형 쿠버네티스가 아닌 직접 설치 클러스터에서는 `node-role.kubernetes.io/control-plane:NoSchedule` taint가 워커에도 남아 있어 워크로드가 Pending이 됩니다. 1.34 이상에서는 이벤트에 키가 안 나오므로 `kubectl describe node`의 Taints 줄을 직접 봐야 합니다.
5. **toleration을 넣고 affinity를 빼먹음**: 3.2절의 패턴입니다. 배치는 되지만 의도하지 않은 노드로 갈 수 있고, 그 노드가 압박을 받으면 Evicted로 돌아옵니다.

```bash
# taint 추가와 제거
kubectl taint nodes node-1 dedicated=gpu:NoSchedule
kubectl taint nodes node-1 dedicated=gpu:NoSchedule-
kubectl taint nodes node-1 dedicated-

# 노드 상세: Taints, Unschedulable, Conditions, Allocatable를 한 번에
kubectl describe node node-1
```

`kubectl describe node` 출력에서 Taints 줄과 Unschedulable 줄, Conditions(Ready, MemoryPressure, DiskPressure, PIDPressure), Allocatable의 `ephemeral-storage`를 함께 확인하는 습관이 진단 시간을 줄여 줍니다.

---

## 4. nodeAffinity 점검

### 4.1 required와 preferred, 그리고 IgnoredDuringExecution

nodeAffinity는 노드 라벨을 기준으로 파드를 특정 노드로 끌어당기는 규칙입니다. 공식 문서는 두 가지 유형을 정의합니다.

- `requiredDuringSchedulingIgnoredDuringExecution`: 규칙을 만족하는 노드가 없으면 파드를 배치하지 않습니다. `nodeSelector`와 비슷하지만 표현력이 넓습니다.
- `preferredDuringSchedulingIgnoredDuringExecution`: 규칙을 만족하는 노드를 찾으려고 노력하되, 없으면 다른 조건을 만족하는 노드에 배치합니다. 각 항목에는 1에서 100 사이의 `weight`를 줄 수 있고, 점수 합산에 더해집니다.

두 이름에 공통으로 들어 있는 `IgnoredDuringExecution`이 실무에서 가장 자주 오해되는 부분입니다. 공식 문서는 "노드 라벨이 스케줄링 이후에 바뀌어도 파드는 계속 돈다"라고 설명합니다. 즉 nodeAffinity는 배치 시점의 조건이고, 이미 도는 파드를 라벨 변경으로 쫓아내지 않습니다. 노드 라벨이 바뀌었을 때 파드를 내보내는 장치는 `NoExecute` taint이지 affinity가 아닙니다.

### 4.2 선택자 의미론: OR과 AND, operator, matchFields

nodeAffinity의 `nodeSelectorTerms`는 **항목끼리 OR**이고, 한 항목 안의 `matchExpressions`(또는 `matchFields`)는 **표현끼리 AND**입니다. 이 규칙을 반대로 기억하면 "왜 안 걸러지는가"를 헷갈리게 됩니다.

| operator | 동작 |
|---|---|
| `In` | 라벨 값이 목록 중 하나 |
| `NotIn` | 라벨 값이 목록에 없음 |
| `Exists` | 라벨 키가 존재 |
| `DoesNotExist` | 라벨 키가 없음 |
| `Gt`, `Lt` | 라벨 값을 정수로 해석해 비교 |

`NotIn`과 `DoesNotExist`로 노드 안티 어피니티를 흉내 낼 수 있지만, 공식 문서는 특정 노드를 피하는 용도라면 taint를 쓰라고 안내합니다.

여기에 자주 놓치는 규칙이 셋 있습니다.

1. **nodeSelector와 nodeAffinity를 같이 쓰면 둘 다 만족해야 합니다.** 한쪽만 맞는 노드는 거절됩니다.
2. **빈 선택자는 아무것도 매칭하지 않습니다.** 소스의 주석은 "nil or empty term selects no objects"라고 적고 있습니다. `nodeSelectorTerms: [{}]`처럼 비어 있는 항목만 넣으면 모든 노드가 불일치로 판정됩니다.
3. **matchFields는 사실상 `metadata.name`만 지원합니다.** 스케줄러 헬퍼는 노드 필드로 `metadata.name` 하나만 만들고, `In`이나 `NotIn`으로 노드 이름을 지정하는 용도입니다. 라벨이 아닌 다른 필드를 적으면 매칭되지 않습니다.

v1.20부터 Beta인 스케줄링 프로파일별 `addedAffinity`도 있습니다. `NodeAffinity` 플러그인 설정의 `addedAffinity`는 특정 `schedulerName`을 쓰는 파드 전체에 추가로 적용되며, 파드 스펙에는 보이지 않습니다. 커스텀 스케줄러를 쓰는 클러스터에서 "파드에는 affinity가 없는데 특정 노드에만 간다"면 이 설정을 의심해야 합니다.

### 4.3 라벨이 어긋나는 전형적인 순간

nodeAffinity 불일치는 스펙을 잘못 쓴 경우보다 **노드 집합이 바뀌는 순간**에 자주 터집니다.

1. **노드 풀 교체와 자동 확장**: 관리형 쿠버네티스에서 노드 풀을 교체하거나 오토스케일러가 새 노드를 만들 때, 새 노드에 기대한 라벨이 없는 경우입니다. 예를 들어 파드는 `topology.kubernetes.io/zone: ap-northeast-2a`를 요구하는데 새 노드에 zone 라벨이 노드 풀 설정에 따라 다른 값으로 붙거나 아예 없을 수 있습니다.
2. **클라우드 제공자 라벨의 불안정성**: 공식 문서는 `kubernetes.io/hostname` 같은 표준 라벨 값이 환경에 따라 노드 이름과 같을 수도, 다를 수도 있다고 경고합니다. 호스트 이름을 고정값으로 박아 둔 affinity는 노드가 재생성되면 깨집니다.
3. **오래된 라벨 키**: 예전 `failure-domain.beta.kubernetes.io/zone`을 쓰던 매니페스트가 새 클러스터에서는 `topology.kubernetes.io/zone`만 붙는 경우입니다. 클러스터 업그레이드 후 배포가 멈추는 대표 패턴입니다.
4. **GPU, 아키텍처 같은 특수 라벨**: `kubernetes.io/arch: arm64`, `node.kubernetes.io/instance-type` 등을 요구했는데 조건에 맞는 노드가 전부 다른 워크로드로 차 있는 경우입니다. 이때 메시지는 affinity 불일치가 아니라 자원 부족(`Insufficient cpu`)으로 나올 수 있습니다. 노드는 조건을 만족하지만 그 노드에 자리가 없는 것이기 때문입니다.
5. **오타와 대소문자**: 라벨 값은 대소문자를 구분합니다. `prod`와 `Prod`는 다른 값입니다.

### 4.4 진단 명령과 preemption의 한계

affinity 문제를 진단할 때는 파드가 요구하는 선택자와 클러스터의 노드 라벨을 같은 기준으로 비교해야 합니다.

```bash
# 파드가 요구하는 nodeSelector와 nodeAffinity
kubectl get pod my-pod -o jsonpath='{.spec.nodeSelector}{"\n"}{.spec.affinity.nodeAffinity}{"\n"}'

# 노드 라벨 전체
kubectl get nodes --show-labels

# 특정 라벨을 가진 노드만
kubectl get nodes -l topology.kubernetes.io/zone=ap-northeast-2a

# 라벨이 없는 노드 찾기(JSONPath는 없음 비교가 번거로워 jq를 권장)
kubectl get nodes -o json | jq -r '.items[] | select(.metadata.labels["accelerator"] == null) | .metadata.name'
```

여기서 중요한 성질이 하나 있습니다. 소스에서 `NodeAffinity` 플러그인은 불일치를 `UnschedulableAndUnresolvable`로 반환합니다. 이 상태는 선점(preemption)으로도 해소할 수 없는 거절로 취급되므로, affinity 불일치가 원인이면 선점 단계에서 "Preemption is not helpful for scheduling" 같은 문구만 남고 다른 파드를 내보내려 하지 않습니다. affinity 불일치를 만났을 때 "파드를 지워서 자리를 만들면 되겠지"라는 접근이 통하지 않는 이유입니다.

반대로 `Insufficient cpu` 같은 자원 부족은 선점이 시도됩니다. `preemption:` 뒤에 "No preemption victims found for incoming pod"가 나오면 "우선순위가 낮은 파드도 없어서 비울 수 없다"는 뜻이고, `nominatedNodeName`이 파드 상태에 찍혔다면 "그 노드의 희생 파드가 정리되기를 기다리는 중"으로 읽으면 됩니다.

---

## 5. ephemeral-storage 압박과 Evicted

### 5.1 무엇이 ephemeral-storage로 계산되는가

ephemeral-storage는 노드에 로컬로 붙은 저장 공간입니다. 공식 문서는 파드가 스크래치 공간, 캐시, 로그에 쓰는 용도라고 설명합니다. kubelet이 파드 단위로 세는 항목은 다음 셋입니다.

- **emptyDir 볼륨**: 단, `medium: Memory`인 tmpfs emptyDir은 메모리 사용으로 계산되고 ephemeral-storage에는 포함되지 않습니다.
- **노드 수준 컨테이너 로그 디렉터리**: 기본 경로는 `/var/log` 아래이며, kubelet은 로그를 ephemeral-storage처럼 취급합니다.
- **컨테이너의 쓰기 가능한 레이어**: 이미지의 읽기 전용 레이어는 여기 포함되지 않습니다.

노드 전체 관점에서는 여기에 **사용하지 않는 컨테이너 이미지**가 더해집니다. `/var/lib/kubelet`처럼 kubelet이 쓰는 경로와 이미지 레이어, 로그가 모두 같은 루트 파일시스템에 있으면 하나의 파일시스템이 nodefs와 imagefs 역할을 같이 맡습니다.

kubelet은 자신이 관찰하는 파일시스템 레이아웃에서만 이 용량을 측정합니다. 공식 문서는 `/var/lib/kubelet`, `/var/log`, 컨테이너 런타임 저장 경로 아래에 별도 파일시스템을 얹는 식으로 레이아웃을 바꾸면 측정이 어긋날 수 있다고 경고합니다.

### 5.2 노드 파일시스템 레이아웃 세 가지와 containerfs

v1.38 문서는 로컬 저장소 레이아웃을 세 가지로 정리합니다.

1. **단일 파일시스템**: rootfs 하나에 emptyDir, 쓰기 레이어, 이미지, 로그가 모두 있습니다. nodefs, imagefs, containerfs가 같은 파일시스템을 가리킵니다.
2. **분리 디스크(split disk)**: 컨테이너 런타임 저장소가 루트와 다른 디스크에 있습니다. imagefs와 containerfs가 같은 파일시스템입니다.
3. **분리 이미지(split image)**: 이미지 읽기 전용 레이어는 별도 imagefs에, 쓰기 레이어는 nodefs에 있습니다. containerfs는 nodefs와 같습니다.

kubelet은 컨테이너 런타임에서 이 레이아웃을 자동으로 알아내고, 그 밖의 구성은 지원하지 않습니다. `containerfs` 계열 신호(`containerfs.available`, `containerfs.inodesFree`)는 `KubeletSeparateDiskGC` feature gate(베타, v1.31부터 기본 활성)가 필요하고, v1.38 기준으로는 CRI-O 1.29 이상만 containerfs 레이아웃을 지원합니다. 또한 containerfs 임계치는 사용자가 직접 덮어쓸 수 없고, containerfs가 nodefs와 같은 파일시스템이면 nodefs 임계치를, imagefs와 같으면 imagefs 임계치를 따릅니다.

이 레이아웃 구분이 중요한 이유는 Evicted 메시지의 숫자를 해석할 때 어느 파일시스템의 용량인지 달라지기 때문입니다. 예를 들어 분리 디스크 레이아웃에서 `imagefs.available`이 떨어지면 "노드 전체 디스크는 남는데 왜 Evicted가 나는가"라는 질문이 생깁니다. 이때는 이미지 레이어를 담는 별도 파일시스템이 원인입니다.

### 5.3 스케줄러는 requests만 본다: Allocatable과 defaulting

ephemeral-storage가 Pending과 Evicted를 모두 만들 수 있는 이유는, 스케줄러와 kubelet이 보는 숫자가 다르기 때문입니다.

**스케줄러 쪽**은 파드의 `requests.ephemeral-storage` 합이 노드의 Allocatable 여유분을 넘는지만 봅니다. `pkg/scheduler/framework/plugins/helper/resource_fit.go`는 `ephemeral-storage` requests가 (Allocatable - 기존 requests 합)보다 크면 `Insufficient ephemeral-storage`를 돌려줍니다. 반대로 requests가 0이면 노드에 디스크가 얼마나 남았든 스케줄링은 통과합니다.

노드의 Allocatable은 용량에서 `kubeReserved`, `systemReserved`, evictionHard 임계치를 뺀 값입니다. 공식 문서의 예시를 그대로 쓰면, 저장소 100Gi 노드에 `kubeReserved` ephemeral-storage 1Gi, `systemReserved` 1Gi, `evictionHard`의 `nodefs.available<10%`를 두면 Allocatable은 88Gi가 됩니다. 스케줄러는 파드 requests 합이 이 88Gi를 넘지 않게 배치합니다.

여기서 자주 놓치는 defaulting 규칙이 있습니다. 공식 문서와 v1.38 API defaulting 코드는 "limit만 지정하고 request를 지정하지 않으면 request가 limit으로 복사된다"고 정의합니다. 예외는 swap과 pid처럼 limit만 지원하는 자원뿐이므로, ephemeral-storage는 limit만 적어도 request로 그대로 잡힙니다. 반대로 **아무것도 적지 않으면 request는 0**이고, 스케줄러는 용량을 거의 고려하지 않습니다.

또 하나, ephemeral-storage는 QoS 클래스 계산에 쓰이지 않습니다. 공식 문서는 "QoS 분류는 EphemeralStorage requests에 적용되지 않는다"고 명시합니다. Guaranteed는 cpu와 memory의 requests와 limits가 모든 컨테이너에서 같을 때만 성립합니다. 그래서 "ephemeral-storage를 꽉 채워 Guaranteed로 막겠다"는 접근은 성립하지 않습니다.

> v1.38에서 Pod 수준 `spec.resources`가 Stable이 됐지만, 공식 문서가 나열하는 지원 자원은 cpu, memory, hugepages뿐입니다. 참고로 `podEphemeralStorageLimitEviction`은 "컨테이너 limit의 합"을 파드 전체 limit으로 계산합니다(5.4절).

### 5.4 kubelet이 축출하는 두 가지 경로

kubelet이 Evicted를 붙이는 경로는 완전히 다릅니다.

**첫째, 노드 압박 임계치다.** kubelet은 eviction 신호를 주기적으로(`housekeeping-interval`, 기본 10초) 평가합니다. hard 임계치의 기본값은 다음과 같습니다.

| 신호 | 기본 hard 임계치 |
|---|---|
| `memory.available` | 100Mi (Linux), 500Mi (Windows) |
| `nodefs.available` | 10% |
| `nodefs.inodesFree` | 5% (Linux) |
| `imagefs.available` | 15% |
| `imagefs.inodesFree` | 5% (Linux) |

여기서 함정이 하나 있습니다. 공식 문서는 "이 기본값은 **어떤 파라미터도 바꾸지 않았을 때만** 적용되고, 하나라도 바꾸면 나머지는 0으로 설정된다"고 설명합니다. 예를 들어 `memory.available`만 500Mi로 바꾸고 nodefs 항목을 적지 않으면, nodefs 쪽 임계치가 0이 되어 디스크 압박 축출이 사실상 꺼져 버립니다. v1.38에는 이를 피하는 `mergeDefaultEvictionSettings`(기본 false) 설정이 있어, true로 두면 지정하지 않은 신호가 기본값을 이어받습니다.

soft 임계치는 `evictionSoft`와 `evictionSoftGracePeriod`를 함께 써야 하고, grace period가 없으면 kubelet이 시작을 거부합니다. soft 축출 때는 `evictionMaxPodGracePeriod`가 파드의 종료 유예 시간을 상한으로 자릅니다. 이 값을 지정하지 않으면 공식 문서는 "graceful termination 없이 즉시 종료된다"고 설명합니다. hard 임계치는 유예 없이 즉시 종료하는 것이 문서의 설명입니다.

임계치가 만족되면 kubelet은 먼저 노드 수준 자원을 회수합니다. 단일 파일시스템이면 죽은 파드와 컨테이너를 정리하고 사용하지 않는 이미지를 지웁니다. 분리 레이아웃에서는 nodefs가 임계치면 죽은 파드/컨테이너를, imagefs가 임계치면 사용하지 않는 이미지를 정리합니다. 이 회수로도 임계치가 회복되지 않을 때 파드 축출이 시작됩니다.

또한 kubelet은 임계치에 닿으면 노드 조건(MemoryPressure, DiskPressure, PIDPressure)을 켭니다. `evictionPressureTransitionPeriod`(기본 5분)는 이 조건이 켜졌다 꺼졌다 하는 진동을 막기 위한 전환 대기 시간입니다. 그래서 임계치를 잠깐 넘었다가 회복돼도 DiskPressure 조건과 `disk-pressure` taint가 5분가량 남아 있을 수 있는데, 이 동안 새 파드는 Pending이 됩니다.

**둘째, 파드나 컨테이너의 로컬 limit을 넘은 경우다.** 노드 전체가 여유로워도 다음 셋 중 하나에 해당하면 kubelet은 그 파드를 즉시 축출합니다.

1. **컨테이너 쓰기 레이어와 로그 사용량이 컨테이너의 ephemeral-storage limit을 초과**: 메시지는 `Container <이름> exceeded its local ephemeral storage limit "<크기>".` 형식입니다.
2. **파드 전체 사용량이 컨테이너 limit의 합을 초과**: 공식 문서대로 kubelet은 파드의 컨테이너 limit을 더해 파드 전체 한도를 계산합니다. 컨테이너 쓰기 레이어, 로그, emptyDir 사용량을 합쳐 이 한도를 넘으면 축출합니다. 메시지는 `Pod ephemeral local storage usage exceeds the total limit of containers <크기>.` 형식입니다.
3. **emptyDir이 `sizeLimit`을 초과**: `Usage of EmptyDir volume "<이름>" exceeds the limit "<크기>".` 형식입니다.

이 경로에서 놓치기 쉬운 세부가 있습니다. 파드 전체 한도는 "limit을 선언한 컨테이너들의 limit 합"입니다. 메인 컨테이너에는 limit이 없고 사이드카에만 500Mi limit이 있으면, 파드 전체 한도가 500Mi로 잡혀 메인 컨테이너와 emptyDir까지 그 울타리 안에 들어옵니다. 사이드카를 주입하는 서비스 메시나 로그 에이전트를 쓰는 클러스터에서 실제로 발생하는 패턴입니다.

또한 이 축출들은 노드 압박과 달리 회수 단계 없이 바로 파드를 내보내고, `DisruptionTarget` 조건에 reason `TerminationByKubelet`을 붙입니다. kubelet은 critical pod로 분류되는 파드(static pod, mirror pod, priority가 system-critical 이상인 파드)는 축출 대상에서 건너뜁니다.

### 5.5 축출 메시지로 원인 읽기

Evicted 파드의 `status.message`에는 원인을 설명하는 문장이 들어 있습니다. 형식은 `pkg/kubelet/eviction/helpers.go`의 상수로 고정되어 있습니다.

- 노드 압박: `The node was low on resource: ephemeral-storage. Threshold quantity: 1Gi, available: 950Mi. ` 뒤에 요청을 초과한 컨테이너가 있으면 `Container app was using 2Gi, request is 1Gi, has larger consumption of ephemeral-storage. `가 붙습니다.
- 컨테이너 limit 초과: `Container app exceeded its local ephemeral storage limit "1Gi". `
- 파드 limit 초과: `Pod ephemeral local storage usage exceeds the total limit of containers 2Gi. `
- emptyDir limit 초과: `Usage of EmptyDir volume "cache" exceeds the limit "500Mi". `

메시지에 `Threshold quantity`와 `available`이 있으면 노드 압박(임계치) 경로이고, "exceeded its ... limit"이 있으면 파드 스펙의 limit 경로입니다. 이 구분만 해도 "노드를 늘려야 하는가, 파드 스펙을 고쳐야 하는가"의 방향이 정해집니다.

```bash
# Evicted 파드의 reason과 message를 한 번에
kubectl get pod my-pod -o jsonpath='{.status.phase}{"\n"}{.status.reason}{"\n"}{.status.message}{"\n"}'

# 종료된 파드 전체를 reason과 함께 보기
kubectl get pods -A --field-selector=status.phase=Failed -o custom-columns='NS:.metadata.namespace,POD:.metadata.name,REASON:.status.reason,MESSAGE:.status.message'
```

한 가지 더, 종료된 파드는 `terminated-pod-gc-threshold`(kube-controller-manager, 기본 12,500)를 넘어서야 컨트롤러가 정리하기 시작합니다. 장애 직후 클러스터에 Failed 파드가 수북이 남아 있는 것은 정상 동작이며, 증거를 확인한 뒤에는 `kubectl delete pod --field-selector=status.phase=Failed`로 지워도 됩니다.

### 5.6 축출 순서와 우선순위

노드 압박 축출 순서는 QoS 클래스가 아니라 **요청을 초과했는지**와 **파드 우선순위**로 정해집니다. 공식 문서는 다음 순서로 정렬한다고 설명합니다.

1. BestEffort 파드와 Burstable 파드 중 사용량이 request를 초과한 파드. 이들 안에서는 우선순위(Priority) 순, 그다음 요청 대비 초과량 순입니다.
2. Guaranteed 파드와 Burstable 파드 중 사용량이 request 이하인 파드. 이들 안에서는 우선순위 순입니다.

즉 QoS 클래스를 축출 순서의 직접 기준으로 삼는 것은 아니지만, 메모리 압박에서 무슨 일이 벌어질지 예측하는 데는 QoS가 유용합니다. 다만 ephemeral-storage requests에는 QoS가 적용되지 않으므로 디스크 압박에서는 이 추정이 맞지 않습니다. inode와 PID 압박은 request 자체가 없어 우선순위로만 정렬합니다.

디스크 사용량 정렬 기준은 레이아웃에 따라 다릅니다. 단일 파일시스템이면 nodefs 신호가 발동했을 때 파드의 전체 디스크 사용량(로컬 볼륨, 로그, 모든 컨테이너의 쓰기 레이어)으로 정렬합니다. 분리 디스크 레이아웃에서 nodefs가 발동하면 nodefs 사용량(로컬 볼륨과 로그), imagefs가 발동하면 컨테이너 쓰기 레이어 사용량으로 정렬합니다. v1.38에서는 containerfs가 발동하면 로컬 볼륨, 로그, 쓰기 레이어 합으로, imagefs가 발동하면 이미지별 디스크 사용량 순위로 정렬합니다.

### 5.7 로그와 emptyDir가 디스크를 먹는 전형적인 패턴

1. **컨테이너 로그 폭주**: 기본 설정은 `containerLogMaxSize` 10Mi, `containerLogMaxFiles` 5입니다. 컨테이너 하나가 최대 50Mi가량의 로그를 남기고, 파드가 많으면 로그만으로 nodefs 수 GB를 채웁니다. 에러를 반복 출력하는 파드가 여러 개면 DiskPressure로 이어집니다.
2. **sizeLimit 없는 emptyDir**: `sizeLimit`이 없는 emptyDir은 노드 디스크를 마음대로 씁니다. 임시 파일, 덤프, 캐시를 여기에 쓰는데 정리가 안 되는 워크로드가 대표적입니다.
3. **삭제된 파일이 열려 있는 경우**: 기본 스캔 방식에서는 kubelet이 열려 있는 삭제 파일의 공간을 사용 중으로 세지 않습니다. 실제 디스크는 차 있는데 사용량 집계가 낮게 나올 수 있습니다. 프로젝트 쿼터 기반 모니터링은 이 공간까지 정확히 세지만 Beta(기본 비활성)이고, user namespace와 파일시스템 설정이 필요합니다.
4. **이미지 교체**: 태그가 계속 바뀌는 이미지를 자주 당기면 imagefs가 커집니다. kubelet이 미사용 이미지를 정리하기 전에 `imagefs.available` 임계치가 걸리면 파드 축출로 이어집니다.
5. **inode 고갈**: 용량은 남았는데 작은 파일을 대량으로 만들어 `nodefs.inodesFree`가 임계치 아래로 떨어지는 경우입니다. 이때는 사용량 정렬이 아니라 우선순위로만 축출합니다.
6. **tmpfs emptyDir 착각**: `medium: Memory`인 emptyDir은 ephemeral-storage가 아니라 메모리로 셉니다. "emptyDir에 쓰다 OOMKilled가 났다"면 이쪽을 봐야 합니다.

### 5.8 진단 명령

```yaml
# 파드 스펙에서 로컬 저장소 관련 설정만 예시로
spec:
  containers:
    - name: app
      resources:
        requests:
          ephemeral-storage: "1Gi"
        limits:
          ephemeral-storage: "2Gi"
  volumes:
    - name: cache
      emptyDir:
        sizeLimit: 500Mi
```

노드 상태와 kubelet이 바라보는 실제 숫자를 대조하는 명령은 다음과 같습니다.

```bash
# 노드 조건과 Allocatable 확인
kubectl get node node-1 -o jsonpath='{range .status.conditions[*]}{.type}={.status}{" "}{end}{"\n"}'
kubectl get node node-1 -o jsonpath='{.status.allocatable}{"\n"}'

# kubelet이 제공하는 Summary API(노드 파일시스템, 이미지 파일시스템, 파드별 ephemeralStorage 사용량)
kubectl get --raw "/api/v1/nodes/node-1/proxy/stats/summary" | jq '{nodefs: .node.fs, imagefs: .node.runtime.imagefs, pods: [.pods[] | {podRef: .podRef.name, ephemeral: .ephemeralStorage}]}'
```

노드에 SSH로 들어갈 수 없을 때는 `kubectl debug node/node-1 -it --image=busybox`로 호스트 파일시스템이 마운트된 디버그 파드를 띄워 `df -h`, `df -i`, `du -sh /host/var/log/pods`처럼 용량과 inode를 직접 볼 수 있습니다. 이 디버그 파드가 올라가는 호스트는 `/host`에 마운트됩니다.

```bash
# kubelet 축출 지표(eviction_signal 레이블 포함)
kubectl get --raw "/api/v1/nodes/node-1/proxy/metrics" | grep kubelet_evictions_total
```

`kubelet_evictions_total`은 kubelet이 시작한 축출 누적 횟수로, `eviction_signal` 레이블에 `nodefs.available`, `imagefs.available`, `ephemeralpodfs.limit`, `ephemeralcontainerfs.limit`, `emptydirfs.limit` 같은 값이 붙습니다. 노드별로 이 지표가 증가하는지 보면 Evicted가 간헐적으로 반복되는지 한 번에 파악할 수 있습니다.

---

## 6. 트리아지 순서와 체크리스트

### 6.1 Pending 파드 트리아지

Pending 파드를 만났을 때는 다음 순서로 좁힙니다.

1. **노드가 정말 비어 있는지 확인**: `kubectl get pod my-pod -o wide`에서 NODE가 `<none>`인지 봅니다. 노드가 이미 찍혀 있다면 스케줄링 문제가 아니므로 이 절차가 아니라 이미지 pull, 볼륨 마운트, 컨테이너 생성 쪽을 봐야 합니다.
2. **사유 문구 확보**: `kubectl describe pod`의 Events 또는 `PodScheduled` 조건 메시지를 읽습니다. 이벤트가 1,024바이트에서 잘렸다면 조건 메시지를 봅니다.
3. **사유를 세 갈래로 나누기**: taint 계열(`untolerated taint(s)`, `were unschedulable`)은 노드 taint와 파드 tolerations를 대조합니다. affinity 계열(`didn't match ... affinity/selector`)은 노드 라벨과 선택자를, 용량 계열(`Insufficient ...`, `Too many pods`, 포트, 볼륨, 토폴로지)은 노드 Allocatable과 기존 requests, 관련 오브젝트를 봅니다.
4. **선점 결과 확인**: `preemption:` 뒤 문구와 `status.nominatedNodeName`을 봅니다. `nominatedNodeName`이 있다면 이미 희생 파드를 정리하는 중일 수 있으므로 잠시 지켜봅니다.
5. **스케줄링 게이트 확인**: 파드의 `spec.schedulingGates`가 비어 있지 않으면 스케줄러는 아예 평가하지 않고 `SchedulingGated` 상태로 둡니다. 게이트를 지워 주는 컨트롤러가 동작하는지 확인합니다.
6. **nodeName 직접 지정 여부 확인**: `spec.nodeName`이 채워진 파드는 스케줄러를 거치지 않습니다. 이 경우 Pending의 원인은 kubelet의 승인 실패이므로 노드의 kubelet 이벤트와 자원을 봅니다.

```bash
# 세 갈래 분류에 쓰는 한 줄 점검
kubectl get pod my-pod -o wide
kubectl get pod my-pod -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}{"\n"}'
kubectl get pod my-pod -o jsonpath='{.spec.schedulingGates}{"\n"}'
kubectl get nodes -o custom-columns='NAME:.metadata.name,UNSCHED:.spec.unschedulable,TAINTS:.spec.taints[*].key'
```

### 6.2 Evicted 파드 트리아지

1. **메시지로 경로 구분**: `status.message`에 `Threshold quantity`가 있으면 노드 압박, "exceeded its ... limit"이 있으면 파드 스펙의 limit 경로입니다. `DeletionByTaintManager`가 보이면 노드 장애로 인한 taint 삭제이고, `PreemptionByScheduler`가 보이면 선점입니다.
2. **노드 압박이라면 노드부터**: 대상 노드의 Conditions(MemoryPressure, DiskPressure, PIDPressure)와 Allocatable, `kubectl describe node`의 Taints를 봅니다. Summary API나 `kubectl debug node`로 nodefs와 imagefs의 실제 available과 inode를 확인합니다.
3. **무엇이 채웠는지 찾기**: 로그(`/var/log/pods`), emptyDir, 이미지 레이어, 쓰기 레이어 순으로 용량을 봅니다. 특정 파드가 눈에 띄게 크면 그 파드의 로그량과 emptyDir 사용을 먼저 봅니다.
4. **limit 경로라면 파드 스펙으로**: 문제 컨테이너의 ephemeral-storage limit, 파드 전체 한도(컨테이너 limit 합), emptyDir의 sizeLimit을 확인합니다. 사이드카에만 limit이 있고 메인 컨테이너에 없는지도 봅니다.
5. **재발 방지 설정 확인**: evictionHard를 일부만 지정해 다른 기본값이 0이 되지 않았는지, `evictionPressureTransitionPeriod` 5분 동안 taint가 남아 후속 파드가 Pending이 되지 않는지, `kubeReserved`와 `systemReserved`가 실제 kubelet과 컨테이너 런타임 사용량을 덮는지 확인합니다.

### 6.3 증상별 첫 명령

| 증상 | 첫 명령 | 판단 기준 |
|---|---|---|
| Pending, 노드 미배정 | `kubectl describe pod` | Events의 `0/N nodes are available` |
| Pending, 사유 없음 | schedulingGates, nodeName 확인 | gated이면 스케줄러 미평가 |
| Evicted, 디스크 | `kubectl describe node` | DiskPressure, nodefs 사용량 |
| Evicted, 로컬 limit | `status.message` 확인 | exceeded its ... limit 문구 |
| 노드 장애 삭제 | node Ready, taint 확인 | DeletionByTaintManager |
| 선점으로 종료 | priorityClassName 확인 | PreemptionByScheduler |

앞의 표에서 "첫 명령"은 `kubectl describe pod`의 Events와 Conditions를 모두 볼 수 있는 가장 짧은 진입점입니다. 그다음에 문구에 따라 노드나 파드 스펙으로 내려가면 됩니다.

### 6.4 예방 설정 체크리스트

- **ephemeral-storage는 request와 limit을 함께 선언한다.** request만 있으면 스케줄러가 용량을 계산하고, limit만 있어도 defaulting으로 request가 잡히지만, 둘 다 없으면 스케줄러는 디스크를 전혀 고려하지 않습니다.
- **emptyDir에는 sizeLimit을 둔다.** 캐시, 임시 파일, 로그 버퍼를 쓰는 emptyDir은 반드시 상한을 정합니다.
- **컨테이너 로그 상한을 조정한다.** 기본 `containerLogMaxSize` 10Mi와 `containerLogMaxFiles` 5가 워크로드 로그량에 맞는지 확인합니다.
- **evictionHard는 항목을 전부 적거나 `mergeDefaultEvictionSettings: true`를 쓴다.** 하나만 바꿨을 때 나머지가 0이 되는 함정을 피합니다.
- **Allocatable과 eviction 임계치를 맞춘다.** `kubeReserved`, `systemReserved`, evictionHard로 예약한 공간이 스케줄러의 Allocatable 계산에 반영되므로, 파드 requests 합이 노드를 넘지 않게 유지해야 합니다.
- **전용 노드는 taint와 라벨을 쌍으로 쓴다.** toleration만 붙이면 다른 노드로 흘러가거나, 라벨 affinity만 붙이면 다른 워크로드가 들어옵니다.
- **라벨 키는 현재 표준을 쓴다.** `topology.kubernetes.io/zone`, `kubernetes.io/arch`처럼 안정된 라벨을 쓰고, 노드 풀 교체 시 새 노드의 라벨을 배포 전에 검증합니다.
- **축출 지표를 본다.** 노드별 `kubelet_evictions_total` 증가와 DiskPressure 조건을 알림으로 걸어 두면 Evicted가 누적되기 전에 대응할 수 있습니다.

---

## 참고 자료

- [Kubernetes Documentation, Node-pressure Eviction (v1.38)](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Kubernetes Documentation, Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Kubernetes Documentation, Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Kubernetes Documentation, Kubernetes Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Kubernetes Documentation, Scheduling Framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Kubernetes Documentation, Pod Priority and Preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [Kubernetes Documentation, API-initiated Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)
- [Kubernetes Documentation, EvictionRequest API](https://kubernetes.io/docs/concepts/scheduling-eviction/evictionrequest-api/)
- [Kubernetes Documentation, Pod Scheduling Readiness](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/)
- [Kubernetes Documentation, Local ephemeral storage](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/)
- [Kubernetes Documentation, Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes Documentation, Node Status](https://kubernetes.io/docs/reference/node/node-status/)
- [Kubernetes Documentation, Reserve Compute Resources for System Daemons](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/)
- [Kubernetes Documentation, Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Kubernetes Documentation, Debugging Kubernetes Nodes With Kubectl](https://kubernetes.io/docs/tasks/debug/debug-cluster/kubectl-node-debug/)
- [Kubernetes Documentation, Node metrics data](https://kubernetes.io/docs/reference/instrumentation/node-metrics/)
- [Kubernetes Documentation, kubelet config v1beta1 (KubeletConfiguration)](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/)
- [Kubernetes Documentation, kubectl taint](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_taint/)
- [Kubernetes Documentation, kube-controller-manager reference](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
- [Kubernetes v1.38 release blog (2026-12-16)](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
- [Kubernetes release-1.38 소스 (scheduler, kubelet eviction, tainteviction, defaults)](https://github.com/kubernetes/kubernetes/tree/release-1.38)
- [KEP-4563 EvictionRequest API](https://www.kubernetes.dev/resources/keps/4563/)
- 이 블로그의 K8s 시리즈: [파드 OOMKilled(exit code 137)와 CrashLoopBackOff](https://find-marshmello.tistory.com/313), [ImagePullBackOff·ErrImagePull 해결](https://find-marshmello.tistory.com/322), [Graceful Shutdown과 preStop 훅](https://find-marshmello.tistory.com/306)
