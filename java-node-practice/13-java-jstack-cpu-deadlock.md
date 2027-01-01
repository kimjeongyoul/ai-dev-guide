# [Java 트러블슈팅] CPU 100%와 스레드 deadlock 해결: jstack 스레드 덤프로 BLOCKED와 경합 지점 진단

운영 중인 Java 서비스의 CPU 사용률이 갑자기 100%에 붙으면서 응답 시간이 치솟는 일이 있습니다. 반대로 CPU는 한가한데 요청이 하나도 끝나지 않고 스레드만 쌓이는 경우도 있습니다. 두 증상은 원인도, 확인해야 할 지표도, 스레드 덤프에서 찾아야 할 키워드도 다릅니다.

본 아티클에서는 `jstack`과 `jcmd Thread.print`로 스레드 덤프를 정확히 얻는 방법, 덤프 헤더와 `Thread.State`(RUNNABLE, BLOCKED, WAITING, TIMED_WAITING)를 읽는 법, OS의 CPU 사용 스레드와 덤프의 스레드를 맞추는 절차, Java-level deadlock과 ownable synchronizer deadlock을 찾는 방법, 그리고 잠금 순서와 타임아웃으로 경합과 데드락을 고치는 패턴을 분석합니다.

이 글의 근거는 JDK 21 `jstack`·`jcmd` 명령 문서, JDK 25 `jcmd` 문서(`Thread.dump_to_file`), Java SE 21 API 문서(`Thread.State`, `ThreadMXBean`, `ThreadInfo`), JEP 425(Virtual Threads), OpenJDK 21u 소스(`javaThread.cpp`, `thread.cpp`, `threads.cpp`, `vmOperations.cpp`, `vmOperation.hpp`, `threadService.cpp`, `vframe.cpp`, `attachListener.cpp`, `diagnosticCommand.cpp`), Spring Boot 3.5와 4.x의 `ThreadDumpEndpoint`, JDK 21 `default.jfc`이며 2027-01-01 기준으로 확인했습니다. 필자가 별도 서버에서 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 덤프와 명령 출력은 형식을 설명하기 위한 예시입니다.

---

## 1. CPU 100%와 deadlock은 같은 증상이 아니다

### 1.1 먼저 가를 것: 증상의 두 갈래

CPU 100%는 스레드가 무언가를 계속 계산하고 있다는 뜻이고, deadlock은 아무도 진행하지 못하고 있다는 뜻입니다. 둘 다 "장애가 났다"로 묶이지만 덤프에서 찾는 신호가 정반대에 가깝습니다. CPU 100%에서는 RUNNABLE 스레드 중 어느 프레임에 머무는지가 핵심이고, deadlock에서는 BLOCKED 또는 WAITING 스레드가 서로를 기다리는 사슬이 핵심입니다. 그 사이에 lock 경합(contention)이 있습니다. 경합은 락을 기다리는 스레드가 많아지지만 소유자가 결국 락을 놓아 주므로 진행은 됩니다.

**표 1.1 CPU 100%, lock 경합, deadlock 비교**

| 구분 | CPU 100% | lock 경합 | deadlock |
|---|---|---|---|
| 대표 증상 | 응답은 되지만 느려지고 노드 CPU 포화 | 특정 기능만 느려지고 대기 증가 | CPU는 낮은데 요청이 끝나지 않음 |
| 스레드 상태 | RUNNABLE 스레드가 특정 프레임에 고정 | BLOCKED 다수, 소유자 스레드는 RUNNABLE | BLOCKED 또는 WAITING 사슬이 움직이지 않음 |
| CPU 지표 | OS 스레드 CPU가 100% 근처 유지 | 중간에서 높음 | 대체로 한가함 |
| 덤프에서 찾을 것 | 반복 덤프에서 같은 top frame | 같은 락 주소를 기다리는 스레드 수 | `Found one Java-level deadlock`, `waiting to lock`, `which is held by` |
| 먼저 할 일 | `top -H`, 반복 덤프, `jstat` | 락 소유자 추적 | 덤프 1회와 deadlock 검색 |

### 1.2 Thread.State 여섯 가지가 말해 주는 것

`Thread.State` API 문서는 여섯 상태가 VM 상태이며 운영체제 스레드 상태를 그대로 반영하지는 않는다고 못 박습니다. 덤프 헤더의 `java.lang.Thread.State:` 줄이 이 값입니다.

**표 1.2 Thread.State의 뜻과 덤프 표기**

| 상태 | API 문서의 뜻 | 덤프 표기 예 | 흔한 원인 |
|---|---|---|---|
| NEW | 아직 시작하지 않은 스레드 | 덤프에 보통 없음 | `Thread` 객체만 생성 |
| RUNNABLE | JVM에서 실행 중. OS 프로세서 등 다른 자원을 기다릴 수도 있음 | `runnable` | CPU 연산, 소켓 읽기, 네이티브 호출 |
| BLOCKED | 모니터 락을 기다림. synchronized 진입 또는 `Object.wait()` 후 재진입 | `waiting for monitor entry`, `BLOCKED (on object monitor)` | synchronized 경합, 모니터 교착 |
| WAITING | `Object.wait()` 무기한, `Thread.join()` 무기한, `LockSupport.park()` | `waiting on condition`, `WAITING (parking)` | ReentrantLock 대기, join, 큐 대기 |
| TIMED_WAITING | `Thread.sleep`, 시간 제한 `wait`, `join`, `parkNanos`, `parkUntil` | `TIMED_WAITING (sleeping)` 등 | sleep, 폴링 대기 |
| TERMINATED | 종료된 스레드 | 덤프 제외 | 작업 끝 |

실무에서 가장 많이 틀리는 해석은 **RUNNABLE을 지금 CPU를 쓰는 스레드로 읽는 것**입니다. Javadoc은 RUNNABLE 스레드를 "executing in the Java virtual machine but it may be waiting for other resources from the operating system such as processor"라고 설명합니다. 소켓 읽기처럼 OS가 데이터를 넣어 주기를 기다리는 스레드도 RUNNABLE로 보입니다. 반대로 CPU를 쓰는 스레드가 Java 코드가 아닐 수도 있습니다. GC 스레드, JIT 컴파일러 스레드, VM 내부 스레드가 여기에 해당합니다.

### 1.3 deadlock은 보통 CPU를 쓰지 않는다

**deadlock에 걸린 스레드는 락을 얻지 못해 잠들어 있으므로 CPU를 거의 쓰지 않습니다.** 모니터링 그래프만 보면 CPU도 정상이고 GC도 정상인데, 요청 타임아웃과 스레드 풀 고갈만 늘어납니다. 그래서 deadlock은 "CPU 100%"보다 "응답 없음, 풀 고갈" 쪽에서 먼저 드러납니다.

반대 경우도 있습니다. 락을 잡으려고 `tryLock`을 간격 없이 반복하거나, 플래그를 `volatile`로 두고 `while` 루프를 도는 코드는 CPU를 태우면서도 진행하지 못하는 livelock이 됩니다. 이때 스레드는 RUNNABLE로 보입니다.

또 하나 구분할 것은 DB의 deadlock입니다. MySQL InnoDB는 교착 상태를 감지해 한쪽 트랜잭션을 롤백하고, 애플리케이션 스레드에는 잠금 대기 타임아웃이나 데드락 오류로 돌아옵니다. JVM 스레드 덤프로는 DB 내부의 잠금 사슬이 보이지 않으므로, [MySQL 트러블슈팅] Lock wait timeout exceeded 해결([/310](https://find-marshmello.tistory.com/310))과 [실전 삽질 2편] 데드락 트랜잭션 순서 꼬임([/262](https://find-marshmello.tistory.com/262))을 함께 봐야 합니다.

> CPU 100%인지 deadlock인지부터 가르면 절반은 끝납니다. CPU 100%는 RUNNABLE 스레드와 OS CPU 지표로, deadlock은 BLOCKED 스레드와 대기 사슬로 추적합니다.

---

## 2. 스레드 덤프를 얻는 방법과 함정

### 2.1 jstack: 가장 먼저 떠오르는 도구

`jstack`의 사용법은 `jstack [options] <pid>`입니다. 대상 JVM의 PID는 `jps -lvm`이나 `ps -ef | grep java`로 찾습니다. JDK 21 문서에 나오는 옵션은 두 가지입니다. `-l`은 락에 대한 추가 정보를 출력하고, `-h` 또는 `-help`는 도움말을 출력합니다. 예를 들어 `jstack -l 48213 > /tmp/dump-1.txt`처럼 파일로 받습니다.

문서는 jstack을 "experimental and unsupported" 명령으로 소개하며 미래 릴리스에서 없어질 수 있다고 경고합니다. 64비트 JVM에서 필요하면 `-J-d64`를 붙이라고 안내합니다. 그래서 최신 환경에서는 같은 JDK에 들어 있는 `jcmd`를 함께 기억하는 편이 좋습니다.

### 2.2 jcmd Thread.print: 같은 내용을 공식 진단 명령으로

JDK 21 `jcmd` 문서의 `Thread.print [options]` 항목은 "Prints all threads with stacktraces"라고 설명하며 영향도(Impact)를 "Medium, depends on the number of threads"로 적습니다. 옵션은 `-e`(확장 스레드 정보 출력)와 `-l`(java.util.concurrent 락 출력) 두 가지입니다. 실행은 `jcmd 48213 Thread.print -l > /tmp/dump-1.txt`처럼 합니다. `jcmd -l`로 현재 실행 중인 JVM 목록을 먼저 볼 수 있습니다.

JDK 21 소스를 보면 `jcmd Thread.print`(`ThreadDumpDCmd`)와 `jstack`이 쓰는 attach 명령 `threaddump`는 같은 방식으로 동작합니다. 스레드와 스택을 출력한 뒤 deadlock 탐지(`VM_FindDeadlocks`)를 실행합니다. 이 탐지는 모니터와 ownable synchronizer 사슬을 모두 검사하므로 `-l` 없이도 잡힙니다. `-l`의 차이는 출력되는 락 정보가 늘어나는 것입니다.

### 2.3 덤프는 safepoint에서 찍힌다

HotSpot에서 `jstack`과 `Thread.print`는 `VM_PrintThreads`라는 VM 오퍼레이션을 실행합니다. VM 오퍼레이션의 기본값은 safepoint 실행(`evaluate_at_safepoint()`가 true)이므로, **덤프를 뜨는 순간 Java 스레드가 모두 멈춥니다.** 게다가 `-l`을 붙이면 동시 락 목록을 얻기 위해 `Heap_lock`을 먼저 잡습니다(`VM_PrintThreads::doit_prologue`). 보통은 아주 짧은 정지지만, 스레드가 수천 개이거나 힙 락이 오래 잡혀 있으면 정지가 길어질 수 있습니다. `jcmd` 문서가 영향도를 "number of threads에 따라 Medium"으로 적는 이유입니다.

그래서 운영 서비스에서 덤프를 연속으로 뜰 때는 간격과 횟수를 정해 두는 편이 안전합니다. 예를 들어 5초 간격으로 3~5회만 받습니다.

### 2.4 JDK 19 이상: Thread.dump_to_file과 JSON

JDK 19에서 가상 스레드(JEP 425)와 함께 `jcmd <pid> Thread.dump_to_file` 명령이 추가됐습니다. JDK 25 `jcmd` 문서에는 옵션 `-format`(plain 또는 json, 기본 plain), `-overwrite`, 파일 경로(`%p`는 PID로 치환)가 정리되어 있고, 설명은 "Dump threads, with stack traces, to a file in plain text or JSON format"입니다. 명령 예시는 `jcmd 48213 Thread.dump_to_file -format=json -overwrite /tmp/dump.json`입니다.

JEP 425는 이 새 덤프의 특징을 이렇게 설명합니다. 가상 스레드를 플랫폼 스레드와 함께 묶어 보여 주고, 네트워크 I/O로 막힌 가상 스레드를 나열하며, 객체 주소·락·JNI 통계·힙 통계는 담지 않고, 덤프를 만드는 동안 애플리케이션을 멈추지 않습니다. 반면 **전통적인 `jstack`과 `Thread.print` 덤프는 가상 스레드를 나열하지 않도록 남겨 두었습니다.**

실제로 JDK 21 소스의 `JavaThread::print_on`은 가상 스레드를 실행 중인 캐리어 스레드 밑에 `Carrying virtual thread #<id>` 줄을 찍습니다. Java 21 이상에서 가상 스레드 기반 서버를 진단한다면 `jstack` 결과만 보고 "스레드가 별로 없는데"라고 판단하면 안 됩니다. 이 구조는 [Java 24 Virtual Thread(JEP 491)](https://find-marshmello.tistory.com/304) 글과 이어집니다.

### 2.5 부착 실패와 대체 방법

`jstack`이나 `jcmd`가 대상 JVM에 붙지 못하고 "Unable to open socket file" 또는 "well-known file is not secure" 같은 오류를 내는 경우가 있습니다. attach 메커니즘이 대상 JVM과 같은 사용자 권한, 접근 가능한 `/tmp`의 통신 소켓을 필요로 하기 때문입니다. 컨테이너 PID 네임스페이스가 다르거나, JVM을 다른 UID로 띄웠거나, `/tmp`가 읽기 전용이면 이런 오류가 납니다.

대응 순서는 이렇습니다.

- 대상 JVM과 같은 UID로 실행합니다. 예: `sudo -u appuser jstack -l 48213`
- 컨테이너 안에서 실행합니다. 예: `kubectl exec -it <pod> -- jcmd 1 Thread.print -l`
- 부착이 계속 안 되면 `kill -3 48213`(SIGQUIT)로 JVM 자체가 스레드 덤프를 표준 출력에 찍게 합니다. systemd라면 journal, Tomcat이라면 catalina.out, 컨테이너라면 컨테이너 로그에서 확인합니다.
- 코어 덤프가 남아 있다면 `jhsdb jstack --exe <java 실행 파일> --core <core 파일>`로 사후에 스택을 볼 수 있습니다. 이 경로는 코어 파일 크기만큼 시간과 디스크가 듭니다.

도구 버전은 대상 JVM과 같은 JDK 계열을 쓰는 것이 안전합니다.

### 2.6 덤프를 다룰 때의 주의

- 원본은 그대로 보관하고 가공은 복사본에서 합니다.
- 스레드 이름, 클래스와 메서드 이름, 사내 패키지 경로가 그대로 드러나므로 사외에 공유하기 전에 마스킹합니다.
- 스레드가 많으면 덤프 파일이 수 MB를 넘기도 하므로 수집 경로의 디스크 여유를 확인합니다.
- 덤프는 safepoint 시점의 한 장면이므로, 한 장으로 추세를 판단하지 않습니다.

> 같은 순간의 덤프 한 장보다 5초 간격의 덤프 여러 장이 훨씬 많은 것을 알려 줍니다.

---

## 3. 덤프 한 줄 읽는 법

### 3.1 스레드 헤더의 필드

JDK 21 `jstack -l` 덤프의 스레드 헤더는 다음 모양입니다.

```text
"http-nio-8080-exec-12" #57 [48213] prio=5 os_prio=0 cpu=98234.71ms elapsed=3600.12s tid=0x00007f8e7c1a8000 nid=0xbc55 runnable  [0x00007f8e5a3f6000]
   java.lang.Thread.State: RUNNABLE
	at com.example.order.CouponCalculator.apply(CouponCalculator.java:118)
	at com.example.order.OrderService.calculate(OrderService.java:64)
```

필드의 의미는 표로 정리할 수 있습니다.

**표 3.1 스레드 헤더 필드의 의미**

| 필드 | 의미 |
|---|---|
| `"http-nio-8080-exec-12"` | 스레드 이름. `Thread` 생성 시 준 이름이나 톰캣·스프링의 기본 이름 |
| `#57` | Java 스레드 ID |
| `[48213]` | OS 스레드 ID(10진수). `top -H`의 TID와 같은 값 |
| `prio=5`, `os_prio=0` | Java 우선순위와 OS 우선순위 |
| `cpu=98234.71ms` | 이 스레드가 지금까지 쓴 CPU 시간 |
| `elapsed=3600.12s` | 스레드가 시작된 뒤 흐른 시간 |
| `tid=0x00007f8e7c1a8000` | HotSpot `JavaThread` 구조체 주소 |
| `nid=0xbc55` | OS 스레드 ID(16진수). 48213을 16진수로 쓴 값 |
| `runnable` | HotSpot 내부 스레드 상태 단어 |
| `[0x00007f8e5a3f6000]` | 스택 주소 힌트 |

OpenJDK 21 소스의 `JavaThread::print_on`은 `#<Java thread id> [<OS thread id>]`를 출력하고, 데몬 스레드면 이름 뒤에 `daemon`을 붙입니다. JDK 19 이전 덤프에는 대괄호가 없고 `nid=0x...`만 있으니, 그때는 16진수 변환이 필요합니다.

**`cpu=` 값은 매우 유용합니다.** 5초 간격으로 받은 두 덤프에서 어떤 스레드의 `cpu=`가 5000ms 늘었다면 그 스레드가 그 사이 코어 하나를 꽉 채운 것입니다. OS 도구를 쓰기 어려운 환경에서도 핫 스레드를 좁힐 수 있습니다.

### 3.2 BLOCKED: 모니터를 기다리는 스레드

두 스레드가 서로 반대 순서로 계좌 객체의 모니터를 잡으려는 상황의 덤프는 이렇게 나옵니다.

```text
"transfer-A-B" #22 [48301] prio=5 os_prio=0 cpu=4.12ms elapsed=1.02s tid=0x00007f8e7c1b2000 nid=0xbc6d waiting for monitor entry  [0x00007f8e5a1f8000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at com.example.bank.TransferService.transfer(TransferService.java:31)
	- waiting to lock <0x00000007c006a2b0> (a com.example.bank.Account)
	- locked <0x00000007c006a1d0> (a com.example.bank.Account)
	at com.example.bank.BankMain.lambda$main$0(BankMain.java:18)
```

`BLOCKED (on object monitor)`는 synchronized 블록이나 메서드에 들어가려고 모니터를 기다린다는 뜻입니다. **`- waiting to lock <주소>`가 얻으려는 모니터이고, `- locked <주소>`가 이미 쥐고 있는 모니터입니다.** 같은 주소를 여러 스레드가 기다리면 그 주소가 경합 지점이고, 그 주소를 `- locked <같은 주소>`로 갖고 있는 스레드를 찾아가면 소유자가 나옵니다.

`Object.wait()`를 쓰는 스레드는 다르게 보입니다. 최상위 프레임이 `java.lang.Object.wait`이고 상태는 `WAITING (on object monitor)`이며, 스택에 `- waiting on <주소>`가 붙습니다. notify를 받고 모니터를 다시 잡으려는 순간에는 `BLOCKED (on object monitor)`와 `- waiting to re-lock in wait() <주소>`가 됩니다. 클래스 초기화 중 다른 클래스를 기다리는 스레드는 `- waiting on the Class initialization monitor for <클래스>` 줄이 붙습니다. 이 문구들은 OpenJDK 21u `vframe.cpp`의 `javaVFrame::print_lock_info_on`에서 출력됩니다.

### 3.3 WAITING (parking): ReentrantLock과 concurrent 큐

`java.util.concurrent`의 락이나 동기화 도구를 기다리는 스레드는 `WAITING (parking)`으로 보입니다.

```text
"worker-lock-1" #33 [48290] prio=5 os_prio=0 cpu=12.21ms elapsed=120.44s tid=0x00007f8e7c1c9000 nid=0xbc5a waiting on condition  [0x00007f8e5a0f7000]
   java.lang.Thread.State: WAITING (parking)
	at jdk.internal.misc.Unsafe.park(java.base@21/Native Method)
	- parking to wait for  <0x0000000718c4a2b0> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)
	at java.util.concurrent.locks.LockSupport.park(java.base@21/LockSupport.java:371)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquire(java.base@21/AbstractQueuedSynchronizer.java)
	at java.util.concurrent.locks.ReentrantLock$Sync.lock(java.base@21/ReentrantLock.java)
	at java.util.concurrent.locks.ReentrantLock.lock(java.base@21/ReentrantLock.java)
	at com.example.order.StockService.decrease(StockService.java:51)
```

여기서 `- parking to wait for <주소> (a ...)` 줄이 핵심입니다. 기다리는 객체가 `ReentrantLock$NonfairSync`처럼 `AbstractOwnableSynchronizer` 구현이면 소유자가 있는 락 대기입니다. `ReentrantReadWriteLock`, `Semaphore`, `CountDownLatch`도 내부적으로 AQS를 쓰므로 모양은 비슷합니다. 다만 `CountDownLatch`처럼 "누가 락을 쥐고 있어서"가 아니라 "카운트가 0이 되지 않아서" 기다리는 경우에는 소유자 사슬이 없습니다. 둘은 `-l`의 소유 목록과 스택 문맥으로 구분해야 합니다.

`Thread.sleep`이나 시간 제한이 걸린 대기는 `TIMED_WAITING`으로 나옵니다. `WAITING`과 `TIMED_WAITING`은 모두 "진행은 되고 있지만 지금은 멈춰 있다"는 뜻이므로, 정상적인 스레드 풀 대기와 비정상 교착을 구분하려면 같은 프레임이 계속 유지되는지와 소유자 사슬을 봐야 합니다.

### 3.4 -l 옵션이 보여 주는 Locked ownable synchronizers

`jstack -l`이나 `jcmd Thread.print -l`은 각 스레드 스택 뒤에 그 스레드가 쥐고 있는 ownable synchronizer 목록을 붙입니다.

```text
   Locked ownable synchronizers:
	- <0x0000000718c4a2b0> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)
```

쥐고 있는 것이 없으면 `- None`이 출력됩니다. 이 목록은 `ConcurrentLocksDump::print_locks_on`이 출력하며, `-l`을 켰을 때만 계산됩니다. 앞 절에서 설명한 `- parking to wait for`, `- waiting to lock`, `- locked` 줄은 `JavaMonitorsInStackTrace` 플래그에 따라 기본 덤프에도 나오지만, 쥐고 있는 동시 락의 전체 목록은 `-l`이 있어야 보입니다. 락 소유자 추적이 목적이라면 `-l`을 붙이는 습관이 좋습니다.

### 3.5 deadlock 탐지가 출력되는 모양

`jstack`과 `jcmd Thread.print`는 스레드 목록 뒤에 deadlock 탐지 결과를 붙입니다. 모니터 교착이면 다음과 같은 블록이 나옵니다.

```text
Found one Java-level deadlock:
=============================

"transfer-A-B":
  waiting to lock monitor 0x00007f8e7c0f5a00 (object 0x00000007c006a1d0, a com.example.bank.Account),
  which is held by "transfer-B-A"
"transfer-B-A":
  waiting to lock monitor 0x00007f8e7c0f6b00 (object 0x00000007c006a2b0, a com.example.bank.Account),
  which is held by "transfer-A-B"

Java stack information for the threads listed above:
===================================================
"transfer-A-B":
	at com.example.bank.TransferService.transfer(TransferService.java:31)
	- waiting to lock <0x00000007c006a1d0> (a com.example.bank.Account)
	- locked <0x00000007c006a2b0> (a com.example.bank.Account)
```

`ReentrantLock` 같은 ownable synchronizer 교착이면 각 스레드 항목의 첫 줄이 조금 다릅니다.

```text
"worker-lock-1":
  waiting for ownable synchronizer 0x0000000718c4a2b0, (a java.util.concurrent.locks.ReentrantLock$NonfairSync),
  which is held by "worker-lock-2"
```

이 문구들은 OpenJDK 21u `threadService.cpp`의 `DeadlockCycle::print_on_with`가 출력합니다. 헤더 사이에 참여 스레드와 서로 기다리는 락이 나오고, 뒤에 각 스레드의 전체 스택이 다시 붙습니다. "Found one"은 교착 사슬 하나를 뜻하므로, 여러 개면 여러 블록이 나옵니다.

**"Java-level"이라는 표현에 주의해야 합니다.** JVM이 Java 모니터와 ownable synchronizer에 대해 찾은 교착이라는 뜻입니다. DB 잠금이나 애플리케이션 수준의 논리적 교착까지 찾아 주지 않습니다.

### 3.6 deadlock 탐지가 못 잡는 것

**표 3.2 교착 유형별로 덤프에서 보이는 모습과 탐지 가능성**

| 교착 유형 | 덤프에서 보이는 상태 | jstack deadlock 탐지 | ThreadMXBean 탐지 |
|---|---|---|---|
| synchronized 모니터 순환 | `BLOCKED (on object monitor)`, `waiting to lock` | 잡힘 | 잡힘 |
| ReentrantLock 등 ownable synchronizer 순환 | `WAITING (parking)`, `parking to wait for` | 잡힘 | 잡힘 |
| `Object.wait()` 후 notify 누락 | `WAITING (on object monitor)`, `java.lang.Object.wait` | 못 잡음 | 못 잡음 |
| CountDownLatch, Semaphore의 카운트 미충족 | `WAITING (parking)` | 못 잡음 | 못 잡음 |
| 스레드 풀 고갈로 인한 `Future.get()` 대기 | `WAITING (parking)` | 못 잡음 | 못 잡음 |
| 가상 스레드가 낀 교착 | 전통 덤프에 가상 스레드가 안 나옴 | 못 잡음 | 못 잡음 |
| DB 교착(InnoDB) | JDBC 호출에서 대기 | 해당 없음 | 해당 없음 |

마지막에서 두 번째 줄은 API 문서에 직접 적혀 있습니다. `findDeadlockedThreads()`는 "Cycles that include virtual threads are not found by this method"라고 명시합니다. OpenJDK 21u `threadService.cpp`도 가상 스레드에 대한 deadlock 탐지를 지원하지 않는다고 주석으로 밝힙니다.

> "Found one Java-level deadlock"이 없는데도 스레드가 멈춰 있다면, 교착이 없는 것이 아니라 탐지 범위 밖의 교착일 수 있습니다. 대기 중인 스레드의 스택을 직접 읽고 소유자나 조건을 추적해야 합니다.
---

## 4. CPU 100%일 때의 진단 절차

### 4.1 전체 순서

CPU 100% 장애에서는 다음 순서로 좁혀 갑니다. 각 단계는 앞 단계 결과에 따라 건너뛸 수 있습니다.

1. 프로세스 CPU와 컨테이너 한도, GC 상태를 확인해 JVM 계산 문제인지 GC 포화인지 가립니다.
2. OS 스레드 단위로 CPU를 태우는 TID 후보를 찾습니다.
3. 5초 간격으로 스레드 덤프를 3~5회 받습니다.
4. 후보 TID를 덤프의 스레드 헤더와 맞춥니다.
5. 덤프 여러 장에서 같은 프레임에 머무는 스레드와 top frame을 찾습니다.
6. 그 프레임이 GC, JIT, VM 내부 스레드인지 애플리케이션 코드인지 구분합니다.
7. 원인이 확인되면 코드나 설정을 고치고, 같은 지표로 회복을 확인합니다.

### 4.2 1단계: 프로세스 CPU와 GC부터 확인

`top -p 48213`으로 프로세스 CPU를 보고, 컨테이너라면 CPU 한도와 throttling을 함께 봅니다. cgroup v2 환경에서는 `/sys/fs/cgroup/cpu.stat`의 `nr_throttled`와 `throttled_usec`가 계속 늘면 한도에 자주 부딪히고 있다는 뜻입니다. 이 경우 스레드 덤프는 정상인데 지연만 커질 수 있으므로 [K8s 심화] 파드 OOMKilled와 JVM 컨테이너 진단([/313](https://find-marshmello.tistory.com/313))의 cgroup 설명을 함께 보는 것이 좋습니다.

그다음 `jstat -gcutil 48213 1000 5`로 GC 추이를 봅니다. JDK 21 기준 열은 `S0`, `S1`, `E`, `O`, `M`, `CCS`, `YGC`, `YGCT`, `FGC`, `FGCT`, `CGC`, `CGCT`, `GCT`입니다. `FGC`와 `FGCT`, 또는 `CGC`와 `CGCT`가 빠르게 늘고 `GCT`가 커지면 CPU를 애플리케이션 코드가 아니라 GC가 쓰고 있을 가능성이 큽니다. `M`(Metaspace) 열이 계속 오르면 [Java 트러블슈팅] OutOfMemoryError: Metaspace([/311](https://find-marshmello.tistory.com/311))의 절차로 넘어갑니다.

### 4.3 2단계: OS 스레드 단위로 후보 찾기

Linux에서는 `top -H -p 48213`으로 프로세스 안의 스레드를 TID 단위로 볼 수 있습니다. 일회성으로 깔끔하게 뽑으려면 다음 명령을 씁니다.

```bash
ps -L -p 48213 -o pid,tid,pcpu,stat,comm --sort=-pcpu | head -20
pidstat -t -p 48213 1 5
```

`ps -L`의 TID가 OS 스레드 ID이고, `top -H`의 PID 열에 보이는 값과 같습니다. JVM 스레드는 OS 이름이 대체로 `java`로 보이므로 이름만으로는 어떤 Java 스레드인지 알 수 없습니다. `/proc/48213/task/48213/comm`에서 잘린 이름을 볼 수는 있지만 15자 제한이 있으므로, 최종 확인은 덤프에서 TID를 매칭해 스택을 읽는 것입니다. **한 스레드가 코어 하나를 꽉 채우면 `%CPU`가 100 근처로 유지됩니다.** 여러 스레드가 20~40%씩 나눠 쓰는 경우도 있으므로 상위 10~20개를 후보로 둡니다.

### 4.4 3단계: 스레드 덤프 3~5회 연속 수집

다음처럼 간단한 루프로 받습니다.

```bash
PID=48213
for i in 1 2 3 4 5; do
  echo "== $(date +%T) dump-$i" >> /tmp/dumps.log
  jcmd "$PID" Thread.print -l > "/tmp/dump-$i.txt"
  sleep 5
done
```

`jstack -l "$PID" > "/tmp/dump-$i.txt"`도 같은 내용입니다. 파일이 비어 있지 않은지, 첫 줄 근처에 `Full thread dump`가 있는지 확인합니다. `jcmd`는 attach 실패 시 오류 메시지를 표준 출력에 남기므로 파일 크기 0과 오류 문구를 꼭 봐야 합니다. 간격은 5초 정도면 충분하고, 일시적인 작업을 걸러 내려면 3회 이상이 좋습니다.

### 4.5 4단계: TID와 덤프의 스레드 맞추기

JDK 19 이상 덤프 헤더에는 OS TID가 10진수로 대괄호에 들어 있으므로 `top -H`의 TID를 그대로 찾으면 됩니다. JDK 8, 11, 17 덤프에는 대괄호가 없으므로 TID를 16진수로 바꿔 `nid=`와 맞춥니다.

**표 4.1 OS TID와 덤프 표기의 대응**

| 출처 | 표기 | 예 |
|---|---|---|
| `top -H`, `ps -L` | 10진수 TID | 48213 |
| jstack 헤더 `[ ]` (JDK 19 이상) | 10진수 OS TID | `[48213]` |
| jstack 헤더 `nid=` | 16진수 OS TID | `nid=0xbc55` |
| `printf '%x' 48213` | 변환 결과 | `bc55` |

```bash
TID=48213
HEX=$(printf '%x' "$TID")
grep -n "nid=0x${HEX} " /tmp/dump-1.txt
grep -n "\[${TID}\]" /tmp/dump-1.txt
```

매칭된 줄에서 25~40줄 아래를 읽으면 그 스레드의 스택입니다. `grep -A 30`으로 바로 붙여 볼 수 있습니다.

```bash
grep -n -A 30 "nid=0xbc55 " /tmp/dump-1.txt
```

### 4.6 5단계: 덤프 여러 장에서 CPU 소비량 비교하기

앞 절에서 본 `cpu=` 필드는 스레드가 지금까지 쓴 CPU 시간입니다. 두 덤프의 차이를 계산하면 그 사이에 어느 스레드가 CPU를 먹었는지 덤프만으로 알 수 있습니다. 다음은 절대 경로를 쓰는 간단한 파이썬 스크립트입니다.

```python
import re
import sys

HEADER = re.compile(
    r'^"([^"]+)" (?:#(\d+) \[(\d+)\] )?.*?cpu=([\d.]+)ms elapsed=([\d.]+)s .*?nid=(0x[0-9a-f]+)'
)


def parse(path):
    result = {}
    with open(path, encoding="utf-8", errors="replace") as f:
        for line in f:
            m = HEADER.match(line)
            if m:
                result[(m.group(1), m.group(6))] = float(m.group(4))
    return result


first = parse(sys.argv[1])
second = parse(sys.argv[2])
rows = []
for key in first.keys() & second.keys():
    rows.append((second[key] - first[key], key[0], key[1]))

rows.sort(reverse=True)
for delta, name, nid in rows[:10]:
    print(f"{delta:10.0f}ms  {name}  ({nid})")
```

`python3 cpu_delta.py /tmp/dump-1.txt /tmp/dump-2.txt`처럼 실행합니다. 두 덤프 간격이 약 5초라면, **5000ms에 가까운 스레드가 코어 하나를 꽉 채운 것입니다.** 정규식의 `#(\d+) \[(\d+)\]` 부분이 선택적으로 되어 있는 이유는 GC 스레드나 VM 내부 스레드처럼 `#id [tid]`가 없는 헤더도 있기 때문입니다.

스레드 수와 상태 분포는 다음 명령으로 셉니다.

```bash
grep -c '^"' /tmp/dump-1.txt
grep -h "java.lang.Thread.State:" /tmp/dump-1.txt | awk '{print $2}' | sort | uniq -c | sort -rn
```

스레드 수가 예상보다 훨씬 많거나 `BLOCKED`, `WAITING`이 비정상적으로 많으면 1.3절의 다른 갈래(경합, 풀 고갈, 교착)도 함께 의심해야 합니다.

### 4.7 6단계: 핫 스레드의 스택 해석

상위 CPU 스레드의 이름과 스택을 보면 대개 다음 중 하나로 나뉩니다.

**표 4.2 CPU를 쓰는 스레드의 종류와 해석**

| 스레드 예 | 덤프에서의 모습 | 의미와 다음 행동 |
|---|---|---|
| `GC Thread#0`, `G1 Conc#0`, `G1 Refine#0`, `G1 Service` | 스택 대신 GC 프레임, `jstat` FGC 증가 | GC 포화. 힙과 GC 로그, 메모리 누수 확인 |
| `C2 CompilerThread0`, `C1 CompilerThread0` | 컴파일 관련 프레임, 기동 직후에만 상위 | 워밍업 구간이면 정상. 지속되면 비정상 |
| `VM Thread`, `VM Periodic Task Thread`, `Service Thread`, `Monitor Deflation Thread` | 짧은 VM 작업 반복 | safepoint나 모니터 정리에 과도한 시간이 쓰이는지 확인 |
| `http-nio-8080-exec-*`, `reactor-http-nio-*` | 애플리케이션과 프레임워크 프레임 | 비즈니스 코드의 CPU 집약 구간 확인 |
| `ForkJoinPool-worker-*`, `pool-1-thread-*` | 병렬 작업 프레임 | 병렬 작업의 분할과 락 경합 확인 |
| 이름 없는 `Thread-N` | 애플리케이션 코드 프레임 | 이름 붙이기부터 개선. 범인 추적이 어려워짐 |

애플리케이션 스레드라면 top frame을 봅니다. **여러 덤프에서 top frame이 거의 그대로면 일시적인 작업이 아니라 핫 루프이거나 아주 큰 입력을 처리하는 중입니다.** 다음 표는 CPU 100%에서 자주 보는 패턴입니다.

**표 4.3 CPU 100%의 흔한 패턴**

| 패턴 | 덤프에서의 신호 | 확인할 것 |
|---|---|---|
| 무한 루프, busy wait | 같은 메서드 프레임이 5회 내내 최상위 | 종료 조건, `volatile` 플래그, `Thread.onSpinWait` |
| 정규식 백트래킹 | `java.util.regex.Pattern` 계열 프레임 | 입력 길이와 정규식 구조, 타임아웃 |
| 컬렉션 제곱 탐색 | `ArrayList.contains`, `indexOf`, 중첩 스트림 | 자료구조를 `Set`이나 `Map`으로 바꿀 수 있는지 |
| 대용량 직렬화 | Jackson, XML 파서, `StringBuilder` 프레임 | 반복 변환, 응답 크기, 스트리밍 처리 |
| GC 스래싱 | GC 스레드가 상위, `jstat` FGC 급증 | 힙 크기, 객체 생성률, 누수 |
| 스레드 폭주 | 스레드 수가 급증 | 풀 설정, 스레드 생성 코드, 타임아웃 |
| synchronized 경합 | 다수 스레드가 같은 주소에서 `BLOCKED` | 소유자 스택과 임계 영역 길이 |
| JNI, 네이티브 라이브러리 | `Native Method` 프레임이 최상위 | 외부 라이브러리 버전, 네이티브 버퍼 |

### 4.8 사례로 보는 판별

첫째, GC가 원인인 경우입니다. `ps -L` 상위에 `GC Thread#0`이나 `G1 Conc#0`이 보이고 `jstat`의 `FGC`와 `FGCT`가 빠르게 증가합니다. 덤프에는 애플리케이션 스레드 대부분이 평소처럼 보이므로 덤프만으로는 원인을 놓치기 쉽습니다. 힙 사용률과 GC 로그를 함께 봅니다.

둘째, 정규식 백트래킹인 경우입니다. 요청 스레드의 top frame이 `java.util.regex.Pattern` 내부에 머물고, 입력 파라미터나 사용자 입력을 검증하는 코드가 위에 있습니다. 부하가 들어올 때만 CPU가 오르고 같은 요청 패턴이 반복된다면 이쪽을 의심합니다.

셋째, synchronized 경합인 경우입니다. **CPU를 쓰는 스레드는 소유자 하나이고, 나머지 수십 개가 같은 주소에서 `BLOCKED`로 대기합니다.** 이때는 CPU 100%보다 대기 시간과 풀 고갈이 먼저 문제가 됩니다. 소유자 스택에서 락을 잡은 채 무엇을 하는지 확인합니다.

> CPU 100%에서는 "어느 스레드가, 어느 프레임에서, 몇 초 동안"을 덤프 여러 장으로 확인합니다. 스레드 하나가 계속 같은 프레임이라면 일시적 작업이 아니라 핫 루프입니다.

---

## 5. deadlock과 경합 지점 찾기

### 5.1 jstack -l에서 deadlock 확인하기

덤프 한 장이면 탐지 결과를 바로 볼 수 있습니다.

```bash
jstack -l 48213 > /tmp/dump-1.txt
grep -n "Found one Java-level deadlock" -A 40 /tmp/dump-1.txt
```

앞 절에서 설명한 것처럼 이 탐지는 `jcmd 48213 Thread.print`에도 자동으로 포함되고, `-l` 없이도 모니터와 ownable synchronizer를 모두 검사합니다. 다만 `-l`을 붙이면 `Locked ownable synchronizers` 목록까지 보여 소유자 추적이 쉬워집니다.

탐지 블록이 없다고 바로 교착이 없다고 결론 내리면 안 됩니다. `BLOCKED` 스레드가 여러 개면 기다리는 락 주소와 쥐고 있는 락 주소를 직접 맞춰 봅니다.

```bash
grep -n "waiting to lock\|waiting for ownable synchronizer" /tmp/dump-1.txt | head -30
grep -n "locked <0x00000007c006a1d0>" /tmp/dump-1.txt
```

두 번째 명령으로 그 주소를 쥔 스레드를 찾고, 그 스레드가 다시 다른 주소를 기다리면 사슬이 이어집니다. **소유자 스레드가 `RUNNABLE`로 정상 작업 중이라면 교착이 아니라 경합입니다.**

### 5.2 ThreadMXBean으로 코드에서 감지하기

JVM 안에서 주기적으로 확인하려면 `java.lang.management.ThreadMXBean`을 씁니다. API 문서는 이 인터페이스가 플랫폼 스레드만 지원하며 가상 스레드는 지원하지 않는다고 명시합니다. `findDeadlockedThreads()`는 객체 모니터 또는 ownable synchronizer를 기다리는 플랫폼 스레드의 교착 순환을 찾아 스레드 ID 배열을 돌려주고, 없으면 `null`을 돌려줍니다. 문서는 "troubleshooting use, but not for synchronization control"이며 비용이 클 수 있는 연산이라고 경고합니다.

다음은 Spring Boot에서 1분마다 교착을 점검해 로그로 남기는 예시입니다.

```java
@Component
public class DeadlockWatchdog {

    private static final Logger log = LoggerFactory.getLogger(DeadlockWatchdog.class);
    private final ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();

    @Scheduled(fixedDelay = 60_000, initialDelay = 60_000)
    public void detect() {
        long[] ids = threadBean.findDeadlockedThreads();
        if (ids == null || ids.length == 0) {
            return;
        }
        ThreadInfo[] infos = threadBean.getThreadInfo(ids, true, true);
        StringBuilder sb = new StringBuilder("deadlock threads=").append(ids.length).append('\n');
        for (ThreadInfo info : infos) {
            if (info == null) {
                continue;
            }
            sb.append(info.getThreadName())
              .append(" state=").append(info.getThreadState())
              .append(" waitingOn=").append(info.getLockName())
              .append(" owner=").append(info.getLockOwnerName())
              .append('\n');
            for (StackTraceElement frame : info.getStackTrace()) {
                sb.append("\tat ").append(frame).append('\n');
            }
        }
        log.error(sb.toString());
    }
}
```

`getThreadInfo(ids, true, true)`의 두 번째 인자는 쥐고 있는 모니터, 세 번째 인자는 쥐고 있는 ownable synchronizer를 함께 가져오라는 뜻입니다. `getLockName()`과 `getLockOwnerName()`은 그 스레드가 락을 기다리는 중이 아니면 `null`을 돌려줍니다.

모니터 교착만 따로 보고 싶으면 `findMonitorDeadlockedThreads()`가 있습니다. API 문서는 이 메서드가 객체 모니터만 검사하므로 ownable synchronizer까지 보려면 `findDeadlockedThreads()`를 쓰라고 안내합니다. 주의할 점은 **두 메서드 모두 가상 스레드가 낀 순환은 찾지 못한다**는 것입니다.

### 5.3 경합 지점을 수치로 보기: blockedCount와 blockedTime

교착까지는 아니고 "어디서 줄 서는지"를 찾을 때는 `ThreadInfo`의 대기 통계를 봅니다. `getBlockedCount()`는 스레드가 `BLOCKED` 상태에 들어간 횟수이고, `getWaitedCount()`는 `WAITING` 또는 `TIMED_WAITING`에 들어간 횟수입니다. 누적 시간인 `getBlockedTime()`과 `getWaitedTime()`은 스레드 경합 모니터링이 켜져 있을 때만 값을 돌려주고, 꺼져 있으면 -1입니다. API 문서는 **스레드 경합 모니터링이 기본적으로 비활성화**되어 있다고 명시합니다.

```java
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
if (bean.isThreadContentionMonitoringSupported()
        && !bean.isThreadContentionMonitoringEnabled()) {
    bean.setThreadContentionMonitoringEnabled(true);
}
ThreadInfo[] all = bean.dumpAllThreads(true, true);
```

`dumpAllThreads(true, true)`는 살아 있는 모든 플랫폼 스레드의 `ThreadInfo`를 모니터와 synchronizer 정보와 함께 돌려줍니다. 비용이 크므로 요청마다 호출하지 말고, 진단 엔드포인트나 주기 작업에서만 씁니다. 경합 모니터링을 켜면 통계를 다시 모으므로 켠 시점부터 누적된다는 점도 기억해야 합니다.

### 5.4 Spring Boot Actuator의 threaddump 엔드포인트

Spring Boot Actuator에는 `threaddump` 엔드포인트가 있습니다. 3.5와 4.x의 `ThreadDumpEndpoint` 소스를 보면 JSON 응답과 `text/plain` 응답 모두 `ManagementFactory.getThreadMXBean().dumpAllThreads(true, true)` 결과를 변환해 돌려줍니다. 급한 장애 때 별도 명령 없이 HTTP로 현재 스레드 상태를 받아 볼 수 있다는 장점이 있습니다.

다만 이 엔드포인트는 내부 클래스 이름과 스레드 스택을 그대로 노출합니다. **인터넷에 공개된 관리 포트에 열어 두면 안 되고, 인증과 내부망 제한을 함께 걸어야 합니다.** 노출 범위 점검은 [보안 심화] Spring Boot Actuator 노출 점검([/315](https://find-marshmello.tistory.com/315))의 기준을 그대로 따르면 됩니다.

### 5.5 도구로 더 빠르게 읽기

같은 텍스트 덤프를 요약해 주는 도구도 있습니다. 온라인 분석기 fastthread나 IntelliJ의 스레드 덤프 분석 기능은 스레드 상태 분포와 긴 스택, 락 소유 관계를 표로 보여 줍니다. 다만 내부 클래스 이름이 담긴 덤프를 외부 서비스에 올리는 것은 사내 정책을 먼저 확인해야 합니다.

JDK에 들어 있는 JFR(JDK Flight Recorder)는 락 대기를 이벤트로 기록합니다. JDK 21 `default.jfc`에는 `jdk.JavaMonitorEnter`, `jdk.JavaMonitorWait`, `jdk.ThreadPark`, `jdk.ThreadSleep` 이벤트가 들어 있습니다. 다음처럼 짧게 기록했다가 이벤트만 뽑아 볼 수 있습니다.

```bash
jcmd 48213 JFR.start name=lock duration=60s filename=/tmp/lock.jfr
jfr print --events jdk.JavaMonitorEnter,jdk.ThreadPark /tmp/lock.jfr | head -80
```

어느 스레드가 어느 스레드를 얼마나 오래 기다렸는지 시간 순서로 볼 수 있어, 덤프 한 장으로는 보이지 않는 경합 빈도를 파악하는 데 도움이 됩니다. CPU 프로파일링이 필요하면 async-profiler 같은 도구를 별도로 설치해 플레임 그래프를 보는 방법도 있습니다.
---

## 6. 고치는 법: 재현에서 수정까지

### 6.1 재현 코드로 확인하기

두 계좌 사이에 반대 방향으로 송금하는 코드는 모니터 교착을 가장 단순하게 재현합니다.

```java
public class DeadlockDemo {

    static final class Account {
        final String id;

        Account(String id) {
            this.id = id;
        }
    }

    static void transfer(Account from, Account to) throws InterruptedException {
        synchronized (from) {
            Thread.sleep(100); // 창을 넓혀 재현 확률을 높인다
            synchronized (to) {
                System.out.println(Thread.currentThread().getName() + " transfer done");
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Account a = new Account("A-100");
        Account b = new Account("B-200");
        Thread t1 = new Thread(() -> {
            try {
                transfer(a, b);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "transfer-A-B");
        Thread t2 = new Thread(() -> {
            try {
                transfer(b, a);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "transfer-B-A");
        t1.start();
        t2.start();
        t1.join();
        t2.join();
    }
}
```

이 코드를 실행하고 `jstack -l <pid>`를 받으면 3.5절에서 본 `Found one Java-level deadlock` 블록이 나오고, 두 스레드는 `BLOCKED (on object monitor)`로 서로의 모니터를 기다립니다. `transfer-A-B`는 `A-100`을 쥐고 `B-200`을 기다리며, `transfer-B-A`는 그 반대입니다.

### 6.2 수정 1: 잠금 순서 통일

**교착을 가장 확실하게 예방하는 방법은 여러 락을 잡아야 할 때 모든 코드가 같은 순서로 잡게 하는 것입니다.** 계좌에 정렬 가능한 고유 `id`가 있으므로 작은 쪽을 먼저 잡습니다.

```java
static void transferOrdered(Account from, Account to) throws InterruptedException {
    Account first = from.id.compareTo(to.id) <= 0 ? from : to;
    Account second = (first == from) ? to : from;
    synchronized (first) {
        Thread.sleep(100);
        synchronized (second) {
            System.out.println("transfer done");
        }
    }
}
```

방향이 `A-100`에서 `B-200`이든 그 반대든 항상 `A-100`을 먼저 잡으므로 순환 대기가 만들어지지 않습니다. 정렬 가능한 키가 없다면 계좌 생성 시 증가하는 일련번호 같은 고유 값을 붙여 그 값으로 순서를 정합니다. `System.identityHashCode()`는 값이 겹칠 수 있으므로 단독 기준으로 쓰지 말고, 꼭 써야 한다면 동률일 때를 위한 별도 규칙을 둡니다. 잠금 순서 규칙은 코드 전체에서 지켜야 의미가 있고, 코드 리뷰에서 확인할 항목으로 남기는 것이 좋습니다.

### 6.3 수정 2: tryLock 타임아웃으로 무한 대기 끊기

**`synchronized`에는 락 획득 타임아웃이 없습니다.** 무한 대기를 피해야 하는 곳이라면 `ReentrantLock.tryLock(timeout, unit)`을 씁니다.

```java
private final ReentrantLock lock = new ReentrantLock();
private long balance;

public boolean withdraw(long amount) {
    boolean locked = false;
    try {
        locked = lock.tryLock(500, TimeUnit.MILLISECONDS);
        if (!locked) {
            return false; // 빠르게 실패하고 상위에서 재시도하거나 오류로 돌려준다
        }
        balance -= amount;
        return true;
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return false;
    } finally {
        if (locked) {
            lock.unlock();
        }
    }
}
```

핵심은 `locked` 플래그로 실제로 락을 얻은 경우에만 `unlock()`을 부르는 것입니다. 타임아웃이 지나면 실패로 끝나므로 한쪽이 락을 계속 쥐고 있어도 스레드가 영원히 멈추지 않습니다. 다만 타임아웃만으로는 순환 대기 자체가 사라지지 않고, 모든 스레드가 간격 없이 재시도하면 CPU를 쓰는 livelock이 될 수 있습니다. 잠금 순서와 짧은 임계 영역을 함께 적용해야 합니다.

### 6.4 synchronized 안에서 외부 호출을 하지 않는다

**모니터를 쥔 채 HTTP, DB, 메시지 브로커, 리스너 콜백을 호출하면 그 호출 시간 동안 다른 스레드가 전부 `BLOCKED`로 대기합니다.** 느린 외부 응답 하나가 서비스 전체를 멈춘 것처럼 보이고, 콜백이 다른 락을 다시 잡으면 교착으로 이어질 수 있습니다. 다음 코드는 전형적인 안티패턴입니다.

```java
public synchronized void refreshCache() {
    List<Item> items = remoteClient.fetchAll(); // 네트워크 호출을 락 안에서 수행
    cache = items;
}
```

외부 호출을 락 밖으로 빼고, 결과를 반영하는 짧은 구간만 동기화합니다.

```java
private final AtomicReference<List<Item>> cacheRef = new AtomicReference<>(List.of());

public void refreshCache() {
    List<Item> items = remoteClient.fetchAll();
    cacheRef.set(List.copyOf(items));
}
```

Java 모니터는 같은 스레드가 다시 들어갈 수 있어 재진입은 막지 않습니다. 그래서 `synchronized` 안에서 오버라이드 가능한 메서드나 콜백을 부르면, 그 안에서 다른 객체의 락을 잡는 코드가 실행될 수 있다는 점을 항상 확인해야 합니다.

### 6.5 스레드 풀 고갈형 교착

락 교착이 아닌데도 덤프에서 `Found one Java-level deadlock`이 나오지 않고 스레드만 멈추는 대표 사례가 스레드 풀 고갈입니다. 크기가 8인 풀에 작업이 들어오고, 그 작업이 같은 풀에 또 작업을 제출한 뒤 `Future.get()`으로 결과를 기다리면 8개 스레드가 모두 자기 풀의 빈자리를 기다립니다.

```java
ExecutorService pool = Executors.newFixedThreadPool(8);

String submitNested() throws Exception {
    Future<String> future = pool.submit(() -> pool.submit(() -> "done").get());
    return future.get();
}
```

이때 덤프에는 스레드 8개가 `WAITING (parking)`으로 `FutureTask.get` 아래에 머물고, **jstack의 deadlock 탐지에도 잡히지 않습니다.** 해결은 풀을 분리하거나, 블로킹 없이 `CompletableFuture.thenApplyAsync` 같은 조합으로 이어 붙이거나, Java 21 이상이라면 가상 스레드 실행기를 쓰는 것입니다. 가상 스레드의 기본 구조는 [백엔드 8편] Java Virtual Thread([/298](https://find-marshmello.tistory.com/298))와 [Java 24 Virtual Thread(JEP 491)](https://find-marshmello.tistory.com/304)에서 다뤘습니다.

### 6.6 Spring Boot에서 자주 보는 잠금 실수

**표 6.1 잠금 안티패턴과 대안**

| 안티패턴 | 문제 | 대안 |
|---|---|---|
| 싱글턴 빈의 `synchronized` 메서드 | 모든 요청이 한 모니터에 직렬화 | 임계 영역 축소, 락 분리, 불변 스냅샷 |
| 컨트롤러의 `synchronized (this)` | 톰캣 스레드 전체가 한 락에 몰림 | 상태를 메서드 지역 변수로 |
| `synchronized (str.intern())`, `Integer.valueOf(...)` | JVM 전역 공유 객체나 캐시된 객체에 락 | 전용 `new Object()` 또는 `ReentrantLock` |
| 락 안에서 외부 API, DB, 메시지 발행 | 느린 호출만큼 락 점유 시간 증가 | 호출을 락 밖으로 분리 |
| `ConcurrentHashMap.computeIfAbsent` 안에서 같은 맵 수정 | API 문서가 금지한 재귀 갱신 | 한 번의 원자 연산으로 끝내기 |
| `Collections.synchronizedMap`을 이터레이터로 순회 | 반복 중 동시 수정 | `ConcurrentHashMap` 또는 복사본 순회 |

특히 `synchronized (this)`나 메서드 전체 `synchronized`는 처음에는 정상동작하다가 동시 사용자가 늘면서 스레드가 `BLOCKED`로 쌓이는 원인이 됩니다. **락을 잡지 않아도 안전한 부분(검증, 변환, 외부 호출)을 락 밖으로 밀어내면 대기 시간이 크게 줄어듭니다.**

### 6.7 재발 방지 체크리스트

- 스레드에 이름을 붙입니다. 풀을 직접 만들 때는 `Thread.ofPlatform().name("order-", 0)`처럼 이름을 주거나 `ThreadPoolTaskExecutor.setThreadNamePrefix(...)`를 설정합니다. 덤프에서 범인 찾기가 쉬워집니다.
- 여러 락을 쓰는 곳은 잠금 순서를 정하고 주석과 리뷰 체크리스트로 지킵니다.
- 락 안에서 외부 호출과 콜백을 호출하지 않습니다.
- 타임아웃이 필요하면 `ReentrantLock.tryLock`, 그렇지 않으면 짧은 `synchronized`를 씁니다.
- `ThreadMXBean.findDeadlockedThreads()`를 주기 작업으로 돌려 교착을 로그와 알림으로 남깁니다.
- GC 시간, 전체 스레드 수, `BLOCKED` 스레드 수, 요청 지연을 함께 모니터링합니다.
- CPU가 임계치를 넘으면 스레드 덤프 3~5장을 자동으로 저장하는 스크립트를 둡니다.
- Java 21 이상에서 가상 스레드를 쓴다면 전통 덤프에 보이지 않는다는 점을 기억하고 `jcmd Thread.dump_to_file -format=json`을 함께 활용합니다.

> 잠금은 "짧게, 한 방향으로, 외부 호출 없이"가 기본입니다. `synchronized`에는 타임아웃이 없으므로 타임아웃이 필요하거나 여러 락을 쓰는 곳은 `ReentrantLock`과 잠금 순서를 함께 설계합니다.

---

## 7. 정리

CPU 100%와 deadlock은 같은 "멈춘 서비스"처럼 보이지만 덤프에서 찾는 신호가 다릅니다. **CPU 100%는 OS 스레드 단위의 CPU와 5초 간격 덤프의 `cpu=` 차이, 그리고 반복되는 top frame으로 좁힙니다.** deadlock은 `BLOCKED (on object monitor)`나 `WAITING (parking)`과 `waiting to lock`, `parking to wait for` 주소, 그리고 `Found one Java-level deadlock` 블록으로 찾습니다. 탐지가 되지 않는다면 `Object.wait()` 누락, 풀 고갈, 가상 스레드, DB 잠금처럼 탐지 범위 밖의 원인을 의심합니다.

진단 순서를 한 줄로 줄이면 이렇습니다.

1. 증상이 CPU 100%인지 응답 없음인지 가릅니다.
2. CPU 100%라면 `top -H`와 `jstat -gcutil`로 핫 스레드와 GC 여부를 확인합니다.
3. 5초 간격으로 `jstack -l` 또는 `jcmd Thread.print -l`을 3~5회 받습니다.
4. TID를 `nid=` 또는 `[tid]`로 매칭하고, `cpu=` 차이와 반복 top frame으로 범인을 정합니다.
5. 응답 없음이라면 deadlock 블록을 검색하고, 없으면 `BLOCKED`와 `parking to wait for` 사슬을 직접 추적합니다.
6. 스레드 풀 고갈과 DB 잠금처럼 JVM 밖의 교착도 함께 확인합니다.
7. 잠금 순서, 타임아웃, 외부 호출 분리로 고치고 같은 지표로 회복을 확인합니다.

> 덤프 한 장은 사진이고, 간격을 둔 여러 장은 영상입니다. CPU 100%든 deadlock이든, 사진보다 영상이 원인을 더 정확하게 말해 줍니다.

### 참고 문서

- [Oracle JDK 21 `jstack` 명령 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstack.html)
- [Oracle JDK 21 `jcmd` 명령 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)
- [Oracle JDK 25 `jcmd` 명령 문서(Thread.dump_to_file)](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html)
- [Java SE 21 `Thread.State` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html)
- [Java SE 21 `ThreadMXBean` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/ThreadMXBean.html)
- [Java SE 21 `ThreadInfo` API 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/ThreadInfo.html)
- [JEP 425: Virtual Threads](https://openjdk.org/jeps/425)
- [OpenJDK 21u `javaThread.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/javaThread.cpp)
- [OpenJDK 21u `thread.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/thread.cpp)
- [OpenJDK 21u `threads.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/threads.cpp)
- [OpenJDK 21u `vmOperations.hpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/vmOperations.hpp)
- [OpenJDK 21u `vmOperation.hpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/vmOperation.hpp)
- [OpenJDK 21u `threadService.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/services/threadService.cpp)
- [OpenJDK 21u `vframe.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/runtime/vframe.cpp)
- [OpenJDK 21u `attachListener.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/services/attachListener.cpp)
- [OpenJDK 21u `diagnosticCommand.cpp`](https://github.com/openjdk/jdk21u/blob/master/src/hotspot/share/services/diagnosticCommand.cpp)
- [OpenJDK 21u `default.jfc`](https://github.com/openjdk/jdk21u/blob/master/src/jdk.jfr/share/conf/jfr/default.jfc)
- [Spring Boot `ThreadDumpEndpoint`](https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/management/ThreadDumpEndpoint.java)
- [[MySQL 트러블슈팅] Lock wait timeout exceeded 해결](https://find-marshmello.tistory.com/310)
- [[실전 삽질 2편] 데드락 트랜잭션 순서 꼬임 해결기](https://find-marshmello.tistory.com/262)
- [[Java 트러블슈팅] OutOfMemoryError: Metaspace 원인과 해결](https://find-marshmello.tistory.com/311)
- [[K8s 심화] 파드 OOMKilled(exit code 137)와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)
- [[보안 심화] Spring Boot Actuator 노출 점검](https://find-marshmello.tistory.com/315)
- [[Java 심화] Java 24 Virtual Thread(JEP 491)](https://find-marshmello.tistory.com/304)
- [[백엔드 8편] Java Virtual Thread](https://find-marshmello.tistory.com/298)
