# [Java 심화] Java 24 Virtual Thread(JEP 491) — [백엔드 8편] 이후 synchronized 피닝은 어떻게 달라졌는가

Java 21에서 가상 스레드가 정식 기능이 된 뒤, 관련 글은 거의 예외 없이 같은 주의를 덧붙입니다. `synchronized` 블록이나 메서드 안에서 I/O를 하면 가상 스레드가 carrier 스레드에 고정(pinning)되어 확장성이 무너지니 `ReentrantLock`으로 바꾸라는 것입니다. 이 블로그의 [백엔드 8편]도 3장에서 피닝 현상을 정리하고 해결책으로 `ReentrantLock`을 안내했습니다. 그런데 JDK 24에 포함된 JEP 491은 그 피닝의 원인을 JVM 구현 쪽에서 없앴습니다.

이 변화의 의미는 단순한 성능 개선 한 줄이 아닙니다. `synchronized`를 쓰는 기존 라이브러리와 레거시 코드를 굳이 고치지 않고도 가상 스레드의 확장성을 누릴 수 있게 되었고, Java 21~23 기준으로 "피닝을 피하려면 이렇게 하세요"라고 안내되던 지침 중 상당 부분이 더 이상 필요하지 않게 되었습니다. 반대로 native 코드나 클래스 초기화처럼 여전히 남은 피닝은 무엇인지, 진단 도구는 어떻게 바뀌었는지도 함께 봐야 합니다.

본 아티클에서는 JEP 491이 바꾼 객체 모니터의 구현, 피닝이 사라진 조건과 여전히 남는 조건, `jdk.tracePinnedThreads` 제거와 JFR 이벤트·jcmd·MXBean의 변화, 그리고 Java 21~23 기준으로 작성된 코드를 Java 24 이후로 옮길 때 무엇을 그대로 두고 무엇을 바꿔야 하는지 분석합니다.

이 글의 근거는 OpenJDK JEP 491(2024-07-29 작성, JDK 24 배달, 이슈 JDK-8337395), JEP 444(Java 21 Virtual Threads), JDK 24 프로젝트 페이지와 릴리스 노트(2025-03-18 GA), Oracle JDK 24 Virtual Threads 가이드와 API 문서, OpenJDK jdk24 소스의 JFR 이벤트 정의(`javaThread.cpp`, `objectMonitor.cpp`, `VirtualThread.java`), Spring Boot 공식 문서이며 2026-12-31 기준으로 확인했습니다. 필자가 JDK 24에서 벤치마크를 돌리거나 실험 수치를 측정한 결과는 아니고, 본문에 성능 수치를 인용하지 않습니다. 예제 코드는 동작 설명을 위한 것이며, 버전별 기본값과 옵션 이름은 운영 중인 JDK의 문서를 다시 확인해야 합니다.

---

## 1. [백엔드 8편]이 안내한 것과 그 이후

### 1.1 마운트와 언마운트 — 가상 스레드의 기본 동작

가상 스레드는 JDK가 관리하는 경량 스레드입니다. 코드를 실행하려면 JDK 스케줄러가 가상 스레드를 platform 스레드에 올리는데(mount) 이때 platform 스레드가 가상 스레드의 carrier가 됩니다. 소켓 읽기나 JDBC 호출처럼 블로킹되는 I/O를 만나면 가상 스레드는 carrier에서 내려오고(unmount), carrier는 다른 가상 스레드를 올려 계속 일합니다. JEP 444는 이 스케줄러가 work-stealing 방식의 `ForkJoinPool`이며 FIFO 모드로 동작한다고 설명합니다.

JDK의 스케줄러 평행도(parallelism) 기본값은 사용 가능한 프로세서 수이고, `jdk.virtualThreadScheduler.parallelism` 시스템 속성으로 조정할 수 있습니다. 평행도는 "동시에 virtual thread를 태울 수 있는 platform 스레드 수"를 뜻하며, 스케줄러가 쓸 수 있는 platform 스레드 총수의 상한은 JEP 491의 Alternatives 절에 기본 256개로 언급되어 있습니다(`jdk.virtualThreadScheduler.maxPoolSize`).

### 1.2 8편이 정리한 피닝의 조건

Java 21 기준의 JEP 444는 가상 스레드가 블로킹 연산 중에 언마운트되지 못하는 경우를 두 가지로 정리합니다.

- `synchronized` 블록 또는 메서드 안의 코드를 실행할 때
- native 메서드나 foreign function(FFM API)을 실행할 때

피닝이 생기면 가상 스레드 하나가 블로킹될 때 carrier인 platform 스레드, 나아가 OS 스레드까지 함께 묶여 버립니다. [백엔드 8편] 3장은 이 현상을 "발생 조건: synchronized 블록 내부에서 I/O 작업을 수행하거나 Native Method를 호출할 때", "현상: 가상 스레드가 Carrier Thread에서 언마운트되지 못하고 OS 스레드를 점유", "해결책: synchronized 대신 ReentrantLock"으로 정리했습니다.

이 설명은 Java 21~23까지는 정확했습니다. JEP 491이 바꾼 것은 바로 이 첫 번째 조건입니다. [백엔드 8편] 글은 당시 기준의 기록으로 그대로 두고, 이 글에서 그 이후의 변화를 덧붙입니다.

### 1.3 피닝이 실제로 비용이 되는 이유

JEP 444는 피닝이 애플리케이션을 틀리게 만들지는 않지만 확장성을 해칠 수 있다고 말합니다. 피닝된 가상 스레드가 I/O나 `BlockingQueue.take()` 같은 블로킹 연산을 수행하면 carrier와 OS 스레드가 그 연산이 끝날 때까지 묶입니다. 빈번하고 오래 지속되는 피닝은 carrier를 잡아먹어 처리량을 떨어뜨립니다. JEP 491은 더 나아가, 스케줄러가 쓸 수 있는 platform 스레드가 모두 가상 스레드에 피닝되거나 JVM 안에서 블로킹되면 기아(starvation), 심한 경우 교착(deadlock)까지 생길 수 있다고 설명합니다.

여기에는 중요한 비대칭이 하나 있었습니다. JDK 21의 스케줄러는 `Object.wait()`처럼 JDK 내부에서 carrier를 붙잡는 일부 연산에는 여유 platform 스레드를 확보해 병렬성을 일시적으로 늘려 보상했지만, JEP 444는 "스케줄러는 피닝을 평행도 확장으로 보상하지 않는다"고 명시했습니다. 즉 `synchronized` 때문에 생기는 피닝은 보상 대상이 아니었습니다. 그리고 platform 스레드 총수에는 상한(기본 256)이 있어서, JEP 491은 "`synchronized` 안에서 많은 가상 스레드가 블로킹된다면 평행도를 얼마로 잡아도 도움이 되지 않는다"고 잘라 말합니다.

---

## 2. JEP 491의 핵심 — 모니터의 소유자가 carrier에서 가상 스레드로

### 2.1 왜 synchronized는 가상 스레드를 피닝했나

JEP 491의 Motivation 절은 피닝의 원인을 구현 세부까지 설명합니다. Java의 `synchronized`는 객체마다 붙은 모니터(monitor)로 정의됩니다. 스레드는 `synchronized` 인스턴스 메서드를 실행하기 전에 그 인스턴스의 모니터를 획득하고, 메서드가 끝나면 해제합니다. 문제는 JVM이 "어느 스레드가 모니터를 쥐고 있는가"를 기록할 때 가상 스레드가 아니라 그 가상 스레드가 올라타 있는 platform 스레드(carrier)를 기록했다는 점입니다.

그래서 가상 스레드가 `synchronized` 안에서 언마운트되면 곤란해집니다. 스케줄러가 비어 버린 carrier에 다른 가상 스레드를 곧바로 올릴 텐데, JVM은 그 새 가상 스레드가 carrier를 통해 모니터를 쥐고 있다고 보게 됩니다. 새 가상 스레드가 같은 인스턴스의 다른 `synchronized` 메서드를 호출하거나 모니터를 해제할 수 있게 되어 상호 배제가 깨집니다. 그래서 JVM은 가상 스레드가 `synchronized` 메서드 안에서 언마운트되는 것을 막았습니다. 이것이 피닝입니다.

### 2.2 JDK 24: 가상 스레드가 carrier와 무관하게 모니터를 소유한다

JEP 491은 JVM의 `synchronized` 구현을 바꿔, 가상 스레드가 carrier와 독립적으로 모니터를 획득(acquire)·보유(hold)·해제(release)할 수 있게 했습니다. 마운트와 언마운트가 필요한 장부 정리(bookkeeping)를 대신 수행하므로, 가상 스레드는 `synchronized` 메서드나 문장 안에서도, 또는 모니터를 기다리는 중에도 언마운트되어 다시 마운트될 수 있습니다(다른 carrier에 올라탈 수도 있습니다).

JEP 491의 Summary는 이 변화가 "가상 스레드가 platform 스레드에 피닝되는 거의 모든 경우를 없앤다(eliminate nearly all cases)"고 말합니다. Goals에는 기존 Java 라이브러리가 `synchronized`를 쓰지 않도록 고치지 않고도 가상 스레드와 잘 확장되게 하는 것, 그리고 남아 있는 피닝 상황을 알려 주는 진단을 개선하는 것이 들어 있습니다.

### 2.3 경합 중인 모니터 획득과 Object.wait()도 언마운트된다

JEP 491이 추가로 바꾼 것은 `synchronized` 안에서의 블로킹만이 아닙니다.

- 다른 스레드가 이미 쥐고 있는 모니터를 획득하려고 기다리는 경우: 이제 가상 스레드는 언마운트되어 carrier를 스케줄러에 돌려줍니다. 모니터가 풀리고 JVM이 그 가상 스레드를 계속 실행하기로 고르면, 스케줄러에 제출해 다시 마운트한 뒤 모니터 획득을 다시 시도합니다.
- `Object.wait()`와 시간 제한이 있는 `wait(long)`, `wait(long, int)`: 기다리는 동안과 모니터를 다시 획득하려고 블로킹되는 동안 모두 가상 스레드를 언마운트합니다. `Object.notify()`로 깨워지고 모니터가 풀리면 JVM이 스케줄러에 제출해 실행을 재개합니다.

반면 `ReentrantLock`과 `Condition`은 JDK 21부터 이미 가상 스레드를 피닝하지 않았습니다. JEP 491은 "`synchronized`가 더 이상 가상 스레드를 피닝하지 않게 되었으니, `synchronized`와 `java.util.concurrent.locks` 패키지 중 무엇을 쓸지는 오직 문제 해결에 무엇이 더 맞는지로 고르면 된다"고 정리합니다.

### 2.4 언어 의미론과 API 명세는 그대로다

이 변화는 JVM 구현(Scope: Implementation, Component: hotspot/runtime)의 변경입니다. JEP 491과 함께 승인된 CSR(JDK-8338813)은 "명세 변경은 없다(There are no specification changes)"고 명시합니다. `synchronized`의 상호 배제, `wait`/`notify`의 동작, happens-before 같은 Java 언어 수준의 규칙은 그대로입니다. 바뀐 것은 그 규칙을 구현하는 JVM 내부의 모니터 소유자 기록 방식입니다.

다만 도구 쪽에는 선행 조건이 있었습니다. JEP 491의 Dependencies 절은 Java 23에서 JVMTI 함수 `GetObjectMonitorUsage`의 명세가 바뀌어, 가상 스레드가 소유한 모니터 정보는 더 이상 반환하지 않는다고 적고 있습니다. 가상 스레드가 언마운트된 상태에서 그 가상 스레드가 쥔 모니터를 찾아내려면 큰 장부 비용이 들기 때문입니다. JVM TI로 모니터 소유 정보를 조회하는 진단 도구를 쓴다면 이 차이를 알고 있어야 합니다.

### 2.5 어느 릴리스에 들어갔나

JEP 491은 Release 24로 배달(Closed / Delivered)되었고, JDK 24는 2025-03-18에 GA(정식 출시)되었습니다. JDK 24에는 JEP 491 외에도 JFR·jcmd·JMX 쪽에 가상 스레드 진단을 돕는 항목이 함께 들어갔습니다(6장 참고). JDK 24의 변경은 다음 릴리스인 JDK 25(2025-09-16 GA, 대부분 벤더에서 LTS)에도 그대로 이어집니다. OpenJDK의 "JDK 21 이후 통합된 JEP 목록"에도 JEP 491: Synchronize Virtual Threads without Pinning (24)이 올라 있습니다.

---

## 3. 무엇이 달라지고 무엇이 그대로인가 — 비교 표

### 3.1 블로킹 상황별 피닝 여부

아래 표는 JEP 444(Java 21)의 설명과 JEP 491(Java 24)의 변경 내용을 상황별로 정리한 것입니다.

| 블로킹 상황 | JDK 21~23 | JDK 24 이상 |
|---|---|---|
| `synchronized` 블록·메서드 안에서 소켓 읽기, JDBC 호출, `Thread.sleep` 등 블로킹 | 피닝 — carrier가 블로킹이 끝날 때까지 묶임 | 언마운트 — carrier를 스케줄러에 반환 |
| 다른 스레드가 쥔 모니터를 획득하려고 대기 (`synchronized` 진입) | carrier가 JVM 안에서 블로킹될 때까지 대기 | 언마운트 후, 모니터가 풀리면 다시 마운트해 재시도 |
| `synchronized` 안에서 `Object.wait()` 또는 시간 제한 wait | 피닝 + carrier가 JVM에서 블로킹 | 언마운트, `notify`로 깨우면 스케줄러에 제출 |
| `ReentrantLock.lock()`, `Condition.await()` | 언마운트 | 언마운트 (변화 없음) |
| native 메서드 또는 FFM 호출 중 블로킹 | 피닝 | 피닝 (변화 없음) |
| native·FFM 코드가 Java로 콜백한 뒤 그 Java 코드가 블로킹하거나 모니터를 기다림 | 피닝 | 피닝 (변화 없음), JFR 이벤트 기록 대상 확장 |
| 클래스 초기화(`<clinit>`) 도중 블로킹 | 피닝 | 피닝 (변화 없음) |
| 다른 스레드가 진행 중인 클래스 초기화를 기다림 | VM 안에서 블로킹되어 피닝 | 피닝 (변화 없음), JFR 이벤트 기록 |
| 심볼릭 참조 해석 중 클래스 로딩 때문에 블로킹 | 피닝 | 피닝 (변화 없음) |

표의 아래 네 줄(클래스 로딩·초기화)은 JEP 491의 Future Work 절이 "남아 있는, `synchronized`와 무관한 피닝"으로 꼽은 경우입니다. JEP 491은 이런 경우가 실제로 문제를 일으키는 일은 드물 것이라 보고, 문제가 된다면 다시 다루겠다고 적어 두었습니다.

### 3.2 진단 도구와 이벤트의 변화

| 항목 | JDK 21~23 | JDK 24 이상 |
|---|---|---|
| `-Djdk.tracePinnedThreads=full`·`short` | 피닝 시 스택 트레이스 출력 | 제거 — 지정해도 효과 없음 |
| `jdk.VirtualThreadPinned` JFR 이벤트 | `synchronized` 블록 안에서 블로킹한 가상 스레드 기록 | native·VM 프레임 때문에 생긴 피닝 기록. 파킹, 모니터 획득 대기, `Object.wait`, 클래스 초기화 대기까지 포함 |
| JFR 이벤트 필드 | 이벤트와 스택 트레이스 중심 | `blockingOperation`, `pinnedReason`, `carrierThread` 추가 |
| `jcmd` 진단 명령 | 스레드 덤프 등 | `Thread.vthread_scheduler`, `Thread.vthread_pollers` 추가 |
| JMX | — | `jdk.management.VirtualThreadSchedulerMXBean` 추가 |
| JVM TI `GetObjectMonitorUsage` | 가상 스레드 모니터 조회 가능 | Java 23부터 가상 스레드가 소유한 모니터 정보 미지원 |

---

## 4. 코드로 보는 변화

### 4.1 JDK 21~23에서 carrier를 붙잡던 코드

외부 가격 서비스에서 가격을 받아 오는 캐시를 `synchronized` 메서드로 감싼 흔한 코드입니다.

```java
public class PricingCache {
    private final Map<String, BigDecimal> cache = new HashMap<>();

    public synchronized BigDecimal priceOf(String sku, PriceClient client) {
        BigDecimal cached = cache.get(sku);
        if (cached != null) {
            return cached;
        }

        BigDecimal price = client.fetch(sku);   // 외부 HTTP 호출 — 여기서 블로킹
        cache.put(sku, price);
        return price;
    }
}
```

JDK 21~23에서 이 코드는 `client.fetch(sku)`가 응답을 기다리는 내내 가상 스레드를 carrier에 피닝합니다. 요청이 많으면 carrier가 모두 이런 가상 스레드에 묶여 다른 요청이 실행될 틈이 사라집니다. [백엔드 8편]이 안내한 대로, 이런 코드를 `ReentrantLock`으로 바꾸는 것이 Java 21~23의 처방이었습니다.

### 4.2 같은 코드가 JDK 24에서 하는 일

JDK 24 이상에서는 같은 `PricingCache` 코드가 피닝을 일으키지 않습니다. `client.fetch(sku)`에서 가상 스레드가 언마운트되고 carrier는 다른 가상 스레드를 위해 풀립니다. 이때 객체의 모니터는 여전히 이 가상 스레드가 쥐고 있고, 응답이 도착하면 스케줄러가(이전과 다른 carrier일 수도 있는 platform 스레드에) 다시 올려 실행을 이어갑니다.

이 메서드를 같은 인스턴스에 대해 동시에 호출한 다른 가상 스레드가 있다면 어떻게 될까요. 그 스레드는 모니터를 기다리며 블로킹되는데, JDK 24에서는 이 대기 중에도 언마운트됩니다. JDK 21~23에서는 이 대기까지 carrier를 붙잡았지만 이제는 아닙니다. 다만 상호 배제 자체는 그대로이므로, 먼저 들어온 스레드가 원격 호출을 끝낼 때까지 두 번째 스레드는 기다립니다. "피닝이 사라졌다"는 말이 "대기가 사라졌다"는 뜻은 아닙니다.

### 4.3 Java 21~23에서 쓰던 ReentrantLock 우회

Java 21~23에서 같은 코드를 피닝 없이 돌리려면 `ReentrantLock`으로 바꿨습니다.

```java
public class PricingCache {
    private final Map<String, BigDecimal> cache = new HashMap<>();
    private final ReentrantLock lock = new ReentrantLock();

    public BigDecimal priceOf(String sku, PriceClient client) {
        lock.lock();
        try {
            BigDecimal cached = cache.get(sku);
            if (cached != null) {
                return cached;
            }

            BigDecimal price = client.fetch(sku);
            cache.put(sku, price);
            return price;
        } finally {
            lock.unlock();
        }
    }
}
```

이 코드는 JDK 21~23과 JDK 24 이상에서 모두 가상 스레드를 피닝하지 않습니다. JEP 491은 "이미 `ReentrantLock`으로 옮긴 코드를 `synchronized`로 되돌릴 필요는 없다"고 못 박습니다. 아직 옮기지 않았다면 Java 24 이상에서는 굳이 옮길 이유가 없어졌다는 뜻입니다. 다만 JEP 491은 `java.util.concurrent.locks` API가 `synchronized`와 성능 특성이 다르다고 언급하므로, 이미 쓰고 있는 쪽을 기계적으로 바꿀 필요는 없어도 새 코드는 상황에 맞게 고르면 됩니다.

### 4.4 Object.wait()/notify() — Condition으로 바꿀 필요가 없어졌다

Java 21~23에서는 `synchronized` 안의 `Object.wait()`가 피닝에 더해 carrier가 JVM 안에서 블로킹되는 이중 문제였습니다. 그래서 `Object.wait()`/`notify()`를 `Condition.await()`/`signal()`로 바꾸는 것이 우회책 중 하나였습니다.

```java
class BatchBuffer {
    private final ArrayDeque<String> queue = new ArrayDeque<>();
    private boolean closed;

    synchronized void put(String item) {
        queue.addLast(item);
        notifyAll();
    }

    synchronized String take() throws InterruptedException {
        while (queue.isEmpty() && !closed) {
            wait();     // JDK 21~23: 피닝 + carrier 블로킹, JDK 24 이상: 언마운트
        }
        if (queue.isEmpty()) {
            return null;
        }
        return queue.removeFirst();
    }

    synchronized void close() {
        closed = true;
        notifyAll();
    }
}
```

JDK 24 이상에서는 이 `wait()`에서 가상 스레드가 언마운트되고, `notifyAll()`이 호출되면 스케줄러가 깨워 다시 마운트합니다. 상호 배제와 조건 확인(`while` 루프) 같은 `wait`/`notify` 사용 규칙은 그대로 지켜야 합니다. JEP 491은 `Condition`이 `Object.wait()`/`notify()`에 대응하는 API라고 설명하면서도, `Condition`은 시간 제한이나 인터럽트 가능한 획득, 공정성, 읽기-쓰기 락처럼 더 많은 유연성이 필요할 때 쓰면 된다고 정리합니다.

---

## 5. 여전히 피닝이 남는 곳 — JEP 491의 Future Work

### 5.1 native method와 Foreign Function & Memory API

JEP 491 이후에도 native 코드를 실행하는 동안에는 가상 스레드가 언마운트될 수 없습니다. 여기에는 두 갈래가 있습니다.

- 가상 스레드가 native 메서드나 FFM 다운콜을 호출해 실행하는 동안 블로킹되는 경우
- native 코드(JNI 또는 FFM 업콜)가 Java 코드로 콜백했는데, 그 Java 코드가 블로킹 연산을 하거나 모니터를 기다리는 경우

두 경우 모두 스택에 native 프레임이 남아 있어 피닝되며, JDK 24의 JFR 이벤트에는 `pinnedReason = "Native or VM frame on stack"`으로 잡힙니다. JEP 491은 이런 콜백 경로의 피닝을 놓치지 않도록 `jdk.VirtualThreadPinned` 이벤트 기록 범위를 넓히고, 이유와 carrier 스레드 정보를 싣게 했습니다. native 라이브러리를 쓰는 애플리케이션이라면 콜백에서 오래 걸리는 Java 작업을 하지 않도록 설계하는 편이 안전합니다.

### 5.2 클래스 로딩과 초기화

JEP 491의 Future Work 절은 `synchronized`와 무관하게 남는 피닝 세 가지를 꼽습니다.

- 클래스나 인터페이스의 심볼릭 참조를 해석하다가(JVMS §5.4.3) 클래스 로딩 중 블로킹되는 경우: 스택에 native 프레임이 있어 피닝됩니다.
- 클래스 초기화자 안에서 블로킹되는 경우: 역시 native 프레임 때문에 피닝됩니다.
- 다른 스레드가 진행 중인 클래스 초기화를 기다리는 경우(JVMS §5.5): 가상 스레드가 VM 안에서 블로킹되어 피닝됩니다.

### 5.3 실무 함정: static 초기화 블록

JEP 491은 이 세 경우가 실제로 문제를 일으키는 일은 드물 것이라고 말하지만, 코드를 잘못 짜면 충분히 만날 수 있습니다. 대표적으로 `static` 필드 초기화에서 외부 호출을 하는 경우입니다.

```java
public class ExchangeRateTable {
    static final Map<String, BigDecimal> RATES = loadRates();   // static 초기화 중 외부 호출

    private static Map<String, BigDecimal> loadRates() {
        // DB 조회나 HTTP 호출처럼 오래 걸리는 작업
        ...
    }
}
```

이 클래스를 처음 쓰는 시점이 가상 스레드 위라면, 그 가상 스레드는 `<clinit>` 실행 도중 블로킹되어 피닝됩니다. 더 나쁜 것은 같은 클래스를 동시에 처음 쓰려는 다른 가상 스레드들입니다. 이들은 먼저 진행 중인 초기화가 끝나기를 기다리며 VM 안에서 블로킹되므로, 초기화 시간 동안 전부 피닝됩니다. 이 동작은 JDK 21~23과 JDK 24 이상이 같습니다. `synchronized` 피닝이 사라진 버전에서도 이런 클래스 초기화는 별개로 남아 있으므로, 무거운 초기화는 기동 시점에 미리 끝내거나 별도 `init()` 메서드로 옮겨 `<clinit>`을 짧게 유지하는 것이 좋습니다.

### 5.4 남은 피닝 원인과 대응

| 원인 | JFR `pinnedReason` 예 | 대응 |
|---|---|---|
| native 메서드·FFM 실행 또는 콜백에서 블로킹 | `Native or VM frame on stack` | 콜백에서 블로킹 제거, 별도 스레드·큐로 위임 |
| `static` 초기화(`<clinit>`) 도중 블로킹 | `VM call to <클래스>.<clinit> on stack` | 기동 시 선초기화, `<clinit>` 최소화, `init()` 분리 |
| 다른 스레드의 클래스 초기화 대기 | `Waited for initialization of <클래스> by another thread` | 초기화 시점 분리, 기동 시 로딩 워밍업 |
| 심볼릭 참조 해석 중 클래스 로딩 블로킹 | `Native or VM frame on stack` | 기동 시 클래스 로딩 워밍업 |

표의 `pinnedReason` 문자열은 OpenJDK jdk24 브랜치의 `javaThread.cpp`가 JFR 이벤트에 채우는 값입니다. 같은 소스의 `objectMonitor.cpp`는 모니터 획득 대기에 `Contended monitor enter`, `Object.wait`에 `Object.wait`를 `blockingOperation`으로 기록하고, `VirtualThread.java`는 `LockSupport.park`에 `LockSupport.park`를 기록합니다.

---

## 6. 진단 도구가 바뀌었다

### 6.1 -Djdk.tracePinnedThreads는 제거됐다

JEP 444가 도입한 `jdk.tracePinnedThreads` 시스템 속성은 가상 스레드가 `synchronized` 안에서 블로킹할 때 스택 트레이스를 출력했습니다. JEP 491은 이 속성을 제거했습니다. JVM이 `synchronized`를 더 이상 피닝하지 않게 되었을 뿐 아니라, 이 속성이 스택 트레이스를 임계 영역 안에서 실행되는 코드 도중에 출력해 문제가 되었기 때문입니다. JDK 24 이상에서 `-Djdk.tracePinnedThreads=full` 같은 옵션을 붙여도 아무 효과가 없습니다. 배포 스크립트나 컨테이너 설정에 남아 있다면 지워도 됩니다.

### 6.2 jdk.VirtualThreadPinned JFR 이벤트

남아 있는 피닝을 찾는 주 도구는 JDK Flight Recorder(JFR)의 `jdk.VirtualThreadPinned` 이벤트입니다. Oracle JDK 24 Virtual Threads 가이드에 따르면 이 이벤트는 기본으로 켜져 있고, 임계값 20ms를 넘겨 피닝된 경우에 기록됩니다. JDK 24는 JEP 491을 통해 이 이벤트에 피닝 이유와 carrier 스레드의 식별자를 싣도록 확장했습니다. jdk24 소스 기준 필드는 다음 세 가지입니다.

- `blockingOperation`: 가상 스레드를 블로킹한 연산(`LockSupport.park`, `Contended monitor enter`, `Object.wait` 등)
- `pinnedReason`: 피닝 이유(예: `Native or VM frame on stack`)
- `carrierThread`: 피닝된 가상 스레드가 점유한 carrier 스레드

JEP 491과 함께 승인된 CSR(JDK-8338813)은 이 이벤트의 기록 범위도 넓혔다고 정리합니다. 가상 스레드가 native·VM 프레임 때문에 피닝된 상태에서 파킹되거나, 모니터 획득을 기다리거나, `Object.wait`에 들어갈 때 기록됩니다. 클래스 초기화자 실행 중 블로킹과 다른 스레드의 클래스 초기화 대기까지도 포함하고, `synchronized` 때문에 생기는 피닝은 더 이상 이 이벤트를 만들지 않습니다.

기록과 확인은 다음처럼 합니다.

```bash
java -XX:StartFlightRecording:filename=pinning.jfr,dumponexit=true -jar app.jar
jfr print --events jdk.VirtualThreadPinned pinning.jfr
```

출력은 다음과 같은 모양입니다. 아래 값은 Oracle JDK 문서의 Virtual Threads 가이드에 실린 예시 형식을 옮긴 것입니다.

```
jdk.VirtualThreadPinned {
  startTime = 14:25:32.741 (2025-05-11)
  duration = 12.4 ms
  blockingOperation = "LockSupport.park"
  pinnedReason = "Native or VM frame on stack"
  carrierThread = "ForkJoinPool-1-worker-1" (javaThreadId = 44)
  eventThread = "" (javaThreadId = 58, virtual)
  stackTrace = [
    java.lang.VirtualThread.parkOnCarrierThread(boolean, long) line: 826
    ...
  ]
}
```

JDK 24 이상에서 이 이벤트가 잡힌다면 `synchronized` 때문이 아니라 native 프레임이나 클래스 초기화 때문입니다. `pinnedReason`으로 갈라서 봐야 합니다. 그리고 이벤트는 20ms 임계값을 넘는 피닝만 기록하므로, 이벤트가 없다고 해서 짧은 피닝이 전혀 없다는 뜻은 아닙니다.

### 6.3 jcmd Thread.vthread_scheduler와 Thread.vthread_pollers

JDK 24 릴리스 노트는 jcmd에 가상 스레드 진단용 명령 두 개가 추가됐다고 알립니다.

```bash
jcmd <pid> Thread.vthread_scheduler
jcmd <pid> Thread.vthread_pollers
```

`Thread.vthread_scheduler`는 가상 스레드 스케줄러와 시간 제한 연산을 지원하는 지연 작업 스케줄러의 정보(목표 평행도, 스레드 수, 각종 카운터 등)를 출력합니다. `Thread.vthread_pollers`는 블로킹 네트워크 I/O를 지원하는 I/O 폴러 정보를 출력합니다. 두 명령의 Impact는 Low입니다. 가상 스레드의 스레드 덤프도 필요하면 `jcmd <pid> Thread.dump_to_file -format=text <file>` 또는 `-format=json <file>`로 뜰 수 있습니다. JDK 24 가이드에 따르면 이 덤프에는 네트워크 I/O에서 블로킹된 가상 스레드와 `ExecutorService`가 만든 가상 스레드가 나오고, 객체 주소·락·JNI 통계 같은 전통적인 덤프의 항목은 포함되지 않습니다.

### 6.4 VirtualThreadSchedulerMXBean

JDK 24에는 JMX용 `jdk.management.VirtualThreadSchedulerMXBean`이 추가됐습니다(JDK-8338890). `MBeanServer`에 `jdk.management:type=VirtualThreadScheduler`라는 ObjectName으로 등록되며, `ManagementFactory.getPlatformMXBean(VirtualThreadSchedulerMXBean.class)`로 직접 얻을 수도 있습니다.

```java
var scheduler = ManagementFactory.getPlatformMXBean(VirtualThreadSchedulerMXBean.class);

System.out.println("parallelism=" + scheduler.getParallelism());
System.out.println("poolSize=" + scheduler.getPoolSize());
System.out.println("mounted=" + scheduler.getMountedVirtualThreadCount());
System.out.println("queued=" + scheduler.getQueuedVirtualThreadCount());
```

API 문서가 설명하는 각 값의 의미는 다음과 같습니다.

- `getParallelism()`: 스케줄러의 목표 평행도. 기본값은 사용 가능한 프로세서 수이고, 최소 1, 최대 32767입니다.
- `setParallelism(int size)`: 목표 평행도를 동적으로 바꿉니다. 올리면 더 많은 platform 스레드가 가상 스레드를 태울 수 있고, 내리면 줄어듭니다. 스케줄러가 지원하지 않으면 `UnsupportedOperationException`이 납니다.
- `getPoolSize()`: 스케줄러가 시작했고 아직 종료되지 않은 platform 스레드 수. 가상 스레드를 태우고 있는 스레드와 쉬고 있는 스레드를 모두 포함하며, 목표 평행도보다 클 수 있습니다.
- `getMountedVirtualThreadCount()`: 현재 스케줄러에 마운트된 가상 스레드 수의 추정치. 과대 추정일 수 있습니다.
- `getQueuedVirtualThreadCount()`: 스케줄러에 실행을 위해 대기 중인 가상 스레드 수의 추정치. 역시 과대 추정일 수 있습니다.

### 6.5 스케줄러 지표를 어떻게 읽나

스케줄러는 `ForkJoinPool`이고 JEP 444에 따르면 FIFO 모드로 동작합니다. `mounted`가 `poolSize`에 가깝게 붙어 있고 `queued`가 계속 쌓인다면 carrier가 부족하다는 신호입니다. 원인은 크게 셋으로 나눠 봅니다. CPU를 오래 쓰는 작업이 많거나, 피닝이 남아 있거나, 언마운트되지 않는 블로킹 연산이 있는 경우입니다. JFR의 `jdk.VirtualThreadPinned`로 피닝을 확인하고, 피닝이 아니라면 CPU 사용률과 평행도(`Runtime.availableProcessors()`와 `getParallelism()`)를 비교해 보는 순서가 좋습니다.

JEP 491의 Risks and Assumptions 절은 한 가지 주의를 남깁니다. 스레드가 모니터를 나갈 때 가상 스레드를 스케줄러에 큐잉해야 하는 경우가 생기는데, 이는 platform 스레드를 깨우는 경우보다 아직 효율적이지 않다고 합니다. 그래서 락을 드나드는 코드의 미세한 성능 특성은 Java 21~23과 달라질 수 있습니다. 이는 JEP가 밝힌 가정이지 특정 수치의 벤치마크가 아니므로, 운영 워크로드에서 회귀가 의심되면 부하 테스트로 직접 확인해야 합니다.

---

## 7. Java 24 이후 실무 가이드

### 7.1 synchronized는 다시 써도 되는가

JEP 491의 Description은 이렇게 정리합니다. `synchronized`가 더 이상 가상 스레드를 피닝하지 않으니, `synchronized`와 `java.util.concurrent.locks`의 API 중 무엇을 쓸지는 오직 문제 해결에 무엇이 더 맞는지로 고르면 됩니다. `ReentrantLock`은 `synchronized`와 같은 동작을 하고, `Condition`은 `Object.wait()`/`notify()`에 해당합니다. `locks` 패키지는 공정성, 읽기-쓰기 락, 시간 제한 또는 인터럽트 가능한 획득, 낙관적 읽기 같은 유연성을 더해 줍니다.

새 코드에 대해서는 JEP 491이 Java Concurrency in Practice §13.4의 권고를 인용합니다. 실용적으로는 `synchronized`를 쓰고(더 편리하고 오류가 적음), 더 많은 유연성이 필요할 때 `ReentrantLock`과 `java.util.concurrent.locks`의 API를 쓰라는 것입니다. 어느 쪽이든 락의 범위를 좁혀 경합 가능성을 줄이고, 가능하면 락을 쥔 채 I/O나 다른 블로킹 연산을 하지 말아야 한다는 점도 함께 권고합니다.

### 7.2 피닝이 사라져도 락 안의 장기 블로킹은 그대로 문제다

피닝이 사라졌다는 사실을 "락 안에서 오래 걸리는 작업을 해도 된다"로 오해하면 안 됩니다. `PricingCache` 예제로 돌아가 보면, JDK 24 이상에서 원격 호출 중 가상 스레드는 언마운트되지만 그동안 모니터는 계속 쥐고 있습니다. 같은 인스턴스의 `priceOf`를 호출한 다른 가상 스레드들은 언마운트된 채 기다리고, 이 요청들은 원격 호출이 끝날 때까지 응답하지 못합니다. carrier는 자유로워졌지만 처리량의 병목은 임계 영역에 남아 있습니다.

실무에서는 다음처럼 락 범위를 줄이는 편이 좋습니다.

- 캐시 조회와 원격 호출을 분리해, 원격 호출 결과를 저장하는 짧은 구간에만 락을 잡는다.
- 키별로 락을 나누거나, 동시성을 고려한 자료구조를 쓴다. 이때도 `ConcurrentHashMap.computeIfAbsent`처럼 문서가 "계산은 짧고 단순하게" 유지하라고 안내하는 API는 매핑 함수 안에서 외부 호출을 피한다.
- 락을 쥔 채 `Thread.sleep`, `BlockingQueue.take`, 원격 HTTP 호출, JDBC 쿼리처럼 오래 걸리는 작업을 두지 않는다.

이 원칙은 JDK 버전과 무관합니다. JEP 491은 피닝을 없앴지만 락 경합과 임계 영역 설계 문제는 개발자의 몫으로 남겨 두었습니다.

### 7.3 Spring Boot 설정 예

Spring Boot 공식 문서는 `spring.threads.virtual.enabled=true`로 가상 스레드를 켤 수 있다고 안내하며, "가상 스레드는 Java 21 이상이 필요하고, 최상의 경험을 위해 Java 24 이상을 강력히 권장한다"고 명시합니다. 이 권고의 배경에 JEP 491이 있습니다.

```properties
spring.threads.virtual.enabled=true
spring.main.keep-alive=true
```

문서에 따르면 가상 스레드를 켜면 스레드 풀을 설정하던 속성들(예: `server.tomcat.threads.max`, `spring.task.execution.pool.max-size`)은 더 이상 효과가 없습니다. 가상 스레드는 JVM 전체의 platform 스레드 풀 위에서 스케줄되기 때문입니다. 또 가상 스레드는 데몬 스레드라서 `@Scheduled` 같은 작업으로 JVM을 살려 두는 구조라면 `spring.main.keep-alive=true`가 필요할 수 있습니다.

### 7.4 Java 21에서 Java 24 이상으로 옮길 때 체크리스트

- 사용 중인 JDK가 24 이상인지 확인한다. JDK 21~23에서는 `synchronized` 피닝이 그대로다.
- 배포 스크립트·컨테이너 설정에서 `-Djdk.tracePinnedThreads` 옵션을 찾아 제거한다. JDK 24 이상에서는 효과가 없다.
- 부하 테스트 중 JFR을 켜고 `jfr print --events jdk.VirtualThreadPinned`로 남은 피닝을 확인한다. 임계값 20ms를 넘는 것만 기록된다.
- 이벤트가 잡히면 `pinnedReason`으로 원인을 가른다. `Native or VM frame on stack`이면 native·FFM 콜백, `<clinit>` 관련 문자열이면 클래스 초기화다. `synchronized` 때문이라는 이유는 더 이상 나오지 않는다.
- `jcmd <pid> Thread.vthread_scheduler`와 `VirtualThreadSchedulerMXBean`으로 평행도·pool 크기·mounted·queued를 확인한다.
- 락을 쥔 채 오래 걸리는 I/O가 없는지 코드를 다시 본다. 피닝과 무관하게 남아 있는 병목이다.
- 이미 `ReentrantLock`으로 옮긴 코드는 되돌리지 않는다. 아직 `synchronized`인 코드도 JDK 24 이상에서는 서둘러 바꿀 필요가 없고, 새 코드는 `synchronized`를 기본으로 하되 유연성이 필요할 때 `java.util.concurrent.locks`를 쓴다.
- 락을 드나드는 경로의 성능은 JEP 491이 밝힌 대로 미세한 특성이 달라질 수 있으니, 운영과 같은 워크로드로 회귀 여부를 측정한다.

---

## 8. 마무리 — "synchronized를 피하라"에서 "락 설계를 잘 하라"로

JEP 491은 가상 스레드 도입 이후 가장 자주 반복되던 주의사항 하나를 JVM 구현 쪽에서 정리했습니다. 모니터의 소유자를 carrier가 아니라 가상 스레드로 기록하도록 바꾸면서, `synchronized` 안의 블로킹과 모니터 획득 대기, `Object.wait()`가 모두 carrier를 붙잡지 않게 되었습니다. 그 결과 기존 라이브러리와 레거시 코드를 고치지 않고도 가상 스레드의 확장성을 누릴 수 있게 되었고, `-Djdk.tracePinnedThreads`는 사라지고 JFR 이벤트에는 이유와 carrier 스레드가 붙었습니다.

남은 것은 native 프레임과 클래스 로딩·초기화라는, JEP 491이 명시적으로 Future Work로 남겨 둔 영역입니다. 진단은 `jdk.VirtualThreadPinned` 이벤트의 `pinnedReason`과 `blockingOperation`을 함께 보고, `jcmd Thread.vthread_scheduler`와 `VirtualThreadSchedulerMXBean`으로 스케줄러 상태를 보면 됩니다. 그리고 피닝이 사라진 뒤에도 락을 쥔 채 오래 걸리는 작업을 하지 않고 락 범위를 좁히는 설계 원칙은 그대로 유효합니다. Java 24 이상으로 올린 뒤에는 "피닝을 피했는가"보다 "락 설계가 맞는가"를 점검하는 것이 다음 단계입니다.

### 참고 문서

- OpenJDK JEP 491: Synchronize Virtual Threads without Pinning: `https://openjdk.org/jeps/491`
- OpenJDK JEP 444: Virtual Threads: `https://openjdk.org/jeps/444`
- OpenJDK JDK 24 프로젝트 페이지: `https://openjdk.org/projects/jdk/24/`
- OpenJDK JDK 25 프로젝트 페이지: `https://openjdk.org/projects/jdk/25/`
- OpenJDK, JDK 21 이후 통합된 JEP 목록: `https://openjdk.org/projects/jdk/25/jeps-since-jdk-21`
- Oracle, JDK 24 Virtual Threads 가이드: `https://docs.oracle.com/en/java/javase/24/core/virtual-threads.html`
- Oracle, JDK 24 API — jdk.management.VirtualThreadSchedulerMXBean: `https://docs.oracle.com/en/java/javase/24/docs/api/jdk.management/jdk/management/VirtualThreadSchedulerMXBean.html`
- Oracle, JDK 24 API — java.lang.Thread: `https://docs.oracle.com/en/java/javase/24/docs/api/java.base/java/lang/Thread.html`
- Oracle, JDK 24 Release Notes: `https://www.oracle.com/java/technologies/javase/24all-relnotes.html`
- Oracle, JDK 24 jcmd 매뉴얼: `https://docs.oracle.com/en/java/javase/24/docs/specs/man/jcmd.html`
- OpenJDK CSR JDK-8338813: `https://bugs.openjdk.org/browse/JDK-8338813`
- OpenJDK JEP 491 이슈 JDK-8337395: `https://bugs.openjdk.org/browse/JDK-8337395`
- OpenJDK jdk24 소스 — javaThread.cpp: `https://github.com/openjdk/jdk/blob/jdk24/src/hotspot/share/runtime/javaThread.cpp`
- OpenJDK jdk24 소스 — objectMonitor.cpp: `https://github.com/openjdk/jdk/blob/jdk24/src/hotspot/share/runtime/objectMonitor.cpp`
- OpenJDK jdk24 소스 — VirtualThread.java: `https://github.com/openjdk/jdk/blob/jdk24/src/java.base/share/classes/java/lang/VirtualThread.java`
- Spring Boot 레퍼런스 — SpringApplication(Virtual threads): `https://docs.spring.io/spring-boot/reference/features/spring-application.html`
- Spring Boot 레퍼런스 — Task Execution and Scheduling: `https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html`
