# [Java 트러블슈팅] OutOfMemoryError: Metaspace 원인과 해결: 클래스로더 누수와 MetaspaceSize 점검

서비스가 몇 시간 돌다가 `java.lang.OutOfMemoryError: Metaspace`를 남기고 죽습니다. 그런데 GC 로그를 보면 Java 힙은 여유가 있고, `-Xmx`를 늘려도 며칠 뒤 같은 메시지가 다시 나옵니다. 컨테이너 메모리 사용량은 차오르는데 힙 사용량은 그대로인 경우라면, 의심할 곳은 힙 밖 네이티브 메모리에 있는 클래스 메타데이터, 즉 Metaspace입니다.

본 아티클에서는 Metaspace가 언제 늘고 언제 회수되는지, `OutOfMemoryError: Metaspace`와 `OutOfMemoryError: Compressed class space`가 각각 무엇을 뜻하는지, 클래스로더 누수를 어떤 도구로 어떤 순서로 찾아내고 어떤 설정과 코드로 막는지 분석합니다.

이 글의 근거는 JEP 122, Java SE 21 언어 명세(JLS) 12.7절, JDK 8 HotSpot GC 튜닝 가이드의 Metaspace 절, JDK 21 기준 `java`·`jcmd`·`jstat`·`jmap` 명령 문서, OpenJDK 소스(`globals.hpp`, `metaspace.cpp`, `universe.cpp`), Apache Tomcat과 Spring Boot의 관련 문서와 소스이며 2026-12-31 기준으로 확인했습니다. 필자가 별도의 서버에서 부하 실험이나 벤치마크를 돌려 수치를 측정한 것은 아니며, 본문의 명령 출력은 형식을 설명하기 위한 예시입니다.

---

## 1. `OutOfMemoryError: Metaspace`는 무엇을 뜻하나

### 1.1 PermGen이 사라지고 Metaspace가 생겼다

JDK 8 이전의 HotSpot JVM은 클래스 메타데이터, interned 문자열, 클래스 정적 변수를 `PermGen`이라는 힙 안의 영역에 저장했습니다. 이 영역은 `-XX:MaxPermSize`로 크기를 직접 정해야 했고, 클래스가 많아지면 `java.lang.OutOfMemoryError: PermGen space`로 죽었습니다.

JDK 8의 **JEP 122(Remove the Permanent Generation)**는 이 구조를 바꿨습니다. JEP 122는 클래스 메타데이터를 네이티브 메모리로 옮기고, interned 문자열과 클래스 정적 변수는 Java 힙으로 옮긴다고 설명합니다. 메타데이터 할당은 더 이상 `-XX:MaxPermSize` 같은 고정 상한이 아니라 사용 가능한 네이티브 메모리 양으로 제한됩니다. JEP 122는 또 메타데이터를 클래스로더별 블록 단위로 할당하고, 그 클래스로더가 죽을 때 블록을 해제한다고 밝힙니다.

그래서 JDK 8부터 PermGen이라는 이름은 사라지고 **Metaspace**가 그 자리를 대신합니다. 관련 옵션도 `-XX:MaxMetaspaceSize`, `-XX:MetaspaceSize`로 바뀌었고, 기존 PermGen 옵션은 더 이상 쓰지 않습니다.

**표 1.1 PermGen과 Metaspace 비교**

| 구분 | PermGen (JDK 7 이하) | Metaspace (JDK 8 이상) |
|---|---|---|
| 저장 위치 | Java 힙 안의 영구 영역 | Java 힙 밖 네이티브 메모리 |
| 크기 지정 | `-XX:MaxPermSize` (고정 상한) | `-XX:MaxMetaspaceSize` (기본은 상한 없음) |
| 가득 찼을 때 메시지 | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace` 또는 `Compressed class space` |
| interned 문자열, 클래스 정적 변수 | PermGen | Java 힙 |
| 해제 단위 | 클래스 언로딩 | 클래스로더가 로드한 클래스 언로딩과 청크 회수 |

### 1.2 힙 밖 메모리라서 -Xmx로는 막지 못한다

JDK 8 HotSpot GC 튜닝 가이드는 Metaspace를 이렇게 설명합니다. 클래스 메타데이터는 네이티브 메모리에 할당되고, 그 양은 **기본적으로 무제한**이며, `MaxMetaspaceSize`로 상한을 두라고 안내합니다. HotSpot은 OS에 공간을 요청한 뒤 이를 청크로 나누고, 각 클래스로더는 자기에게 묶인 청크에서 메타데이터를 할당합니다. 클래스가 언로드되면 그 클래스로더의 청크가 재사용되거나 OS로 반환됩니다. 메타데이터는 `malloc`이 아니라 `mmap`으로 잡습니다.

여기서 실무적인 결론이 나옵니다. **Metaspace 부족은 `-Xmx`를 늘려도 해결되지 않습니다.** 힙과 Metaspace는 서로 다른 메모리 공간이고, 힙에 수 GB의 여유가 있어도 Metaspace가 한도에 닿으면 OOM이 납니다. 반대로 `MaxMetaspaceSize`를 정하지 않으면 Metaspace는 호스트나 컨테이너의 남은 네이티브 메모리를 계속 먹습니다.

컨테이너 환경에서는 이 차이가 더 중요합니다. 컨테이너 메모리 한도는 Java 힙뿐 아니라 Metaspace, 스레드 스택, 코드 캐시, 다이렉트 버퍼, GC 내부 구조물까지 모두 합친 값에 걸립니다. `MaxMetaspaceSize`가 무제한이면 JVM이 `OutOfMemoryError: Metaspace`를 던지기 전에 컨테이너 런타임이 프로세스를 먼저 종료할 수 있습니다. 이때 프로세스 종료 코드는 137(OOMKilled)이고, 애플리케이션 로그에는 OOM 메시지조차 남지 않을 수 있습니다.

> `-Xmx`를 늘려도 `OutOfMemoryError: Metaspace`가 반복된다면 문제는 힙이 아니라 클래스 메타데이터입니다. 먼저 Metaspace 사용량과 클래스로더 수를 확인해야 합니다.

### 1.3 메시지가 두 가지다: Metaspace와 Compressed class space

OpenJDK `universe.cpp`는 OOM용 예외 객체를 만들면서 다음 메시지 문자열을 미리 넣어 둡니다. `Java heap space`, `C heap space`, `Metaspace`, `Compressed class space`, `Requested array size exceeds VM limit`, `GC overhead limit exceeded`입니다. 즉 HotSpot은 Metaspace 계열 OOM을 두 종류로 구분합니다.

`metaspace.cpp`의 `report_metadata_oome`는 실패한 할당이 클래스 공간 할당인지와, 커밋된 클래스 공간에 요청 크기를 더한 값이 `CompressedClassSpaceSize`를 넘는지를 보고 `"Compressed class space"` 또는 `"Metaspace"` 문자열을 고릅니다. 클래스 공간은 **압축 클래스 포인터(compressed class pointers)** 가 가리키는 Klass 구조체 영역입니다. HotSpot은 압축 oops(compressed oops)가 켜져 있을 때 객체 헤더의 클래스 포인터를 32비트 오프셋으로 표현하는데, 이 오프셋이 가리킬 수 있는 클래스 메타데이터 영역을 따로 예약해 둡니다. JDK 8 튜닝 가이드에 따르면 이 영역의 크기는 `CompressedClassSpaceSize`로 정하며 기본값은 **1GB**입니다. 초기화 시 `mmap`으로 예약만 하고, 필요할 때마다 커밋합니다. 그리고 `MaxMetaspaceSize`는 **커밋된 압축 클래스 공간과 나머지 클래스 메타데이터의 합**에 적용됩니다.

**표 1.2 두 OOM 메시지의 의미**

| 메시지 | 의미 | 확인할 것 |
|---|---|---|
| `OutOfMemoryError: Metaspace` | 클래스 메타데이터를 더 커밋할 수 없음. `MaxMetaspaceSize` 한도이거나 네이티브 메모리 부족 | 전체 Metaspace used·committed, 클래스로더 수 추이 |
| `OutOfMemoryError: Compressed class space` | 클래스 공간만 따로 가득 참. `CompressedClassSpaceSize` 한도 도달 | `Class` 영역 사용량, 로드된 클래스 수 |

참고로 OpenJDK 소스 주석은 클래스 공간이 `MaxMetaspaceSize`의 80%를 넘지 않도록 자동 조정된다고 설명합니다. `MaxMetaspaceSize`를 1GB보다 작게 잡으면 `CompressedClassSpaceSize`도 그에 맞게 줄어듭니다. 또한 일반적인 사용에서 클래스 공간과 비클래스 공간의 비율은 대략 1:6이고, 작은 클래스가 아주 많으면 1:2까지 내려간다고 이 주석은 덧붙입니다.

### 1.4 MetaspaceSize와 MaxMetaspaceSize는 역할이 다르다

두 옵션은 이름이 비슷하지만 하는 일이 전혀 다릅니다. 둘을 같은 뜻으로 쓰면 설정을 잘못 잡기 쉽습니다.

`-XX:MetaspaceSize`는 JDK 8 `java` 명령 문서에서 "클래스 메타데이터 공간이 처음 이 값을 넘을 때 GC를 유도하는 크기"로 정의됩니다. OpenJDK `globals.hpp`의 설명도 "Metaspace 사용량을 줄이기 위해 GC를 수행하는 첫 번째 임계값"입니다. 이 값은 **상한이 아니라 처음 잡아 두는 하이워터마크(high-water mark)** 이고, GC 이후 사용량에 따라 오르거나 내려갑니다. 기본값은 플랫폼에 따라 다르며 JDK 8 가이드는 12MB에서 20MB 정도라고 설명합니다. 현재 OpenJDK 소스의 64비트 기본값은 21MB입니다.

`-XX:MaxMetaspaceSize`는 커밋될 수 있는 클래스 메타데이터 메모리의 **최대치**입니다. JDK 21 `java` 명령 문서는 "클래스 메타데이터에 할당할 수 있는 네이티브 메모리의 최대 크기이며 기본적으로 제한이 없다"고 설명합니다. OpenJDK 소스에서 기본값은 사실상 무제한을 뜻하는 `max_uintx`입니다.

그 밖에 `-XX:MinMetaspaceFreeRatio`(기본 40)와 `-XX:MaxMetaspaceFreeRatio`(기본 70)가 하이워터마크 조정에 쓰입니다. JDK 8 가이드에 따르면 GC 후 커밋된 Metaspace에서 남은 공간 비율이 Max 비율보다 크면 하이워터마크를 낮추고, Min 비율보다 작으면 높입니다.

**표 1.3 Metaspace 관련 옵션 정리**

| 옵션 | 기본값 | 역할 |
|---|---|---|
| `-XX:MetaspaceSize` | 64비트 OpenJDK 21MB (JDK 8 문서는 플랫폼별 12~20MB) | 첫 GC를 유도하는 하이워터마크. 상한이 아님 |
| `-XX:MaxMetaspaceSize` | 무제한 (`max_uintx`) | 커밋 가능한 클래스 메타데이터 메모리의 최대치 |
| `-XX:MinMetaspaceFreeRatio` | 40 | GC 후 남은 비율이 이보다 작으면 하이워터마크를 높임 |
| `-XX:MaxMetaspaceFreeRatio` | 70 | GC 후 남은 비율이 이보다 크면 하이워터마크를 낮춤 |
| `-XX:CompressedClassSpaceSize` | 1GB (예약 크기) | 압축 클래스 포인터가 쓰는 클래스 공간의 최대 크기 |

> `MetaspaceSize`는 "언제 GC를 유도할지"의 기준이고 `MaxMetaspaceSize`는 "어디까지 커밋을 허용할지"의 한도입니다. `MetaspaceSize`를 키우면 초반의 메타데이터 GC가 줄어들 뿐, 메모리 상한이 생기지는 않습니다.

---

## 2. Metaspace는 어떻게 할당되고 회수되나

### 2.1 클래스로더 단위의 청크 할당

JDK 8 튜닝 가이드의 설명을 다시 정리하면 이렇습니다.

- HotSpot은 OS에서 공간을 요청해 **청크**로 나눕니다.
- 청크는 특정 **클래스로더**에 묶이고, 그 로더가 로드하는 클래스의 메타데이터가 그 청크에 할당됩니다.
- 클래스가 언로드되면 그 클래스로더의 청크가 재사용 풀로 돌아가거나 OS로 반환됩니다.
- 압축 클래스 포인터를 쓰면 메타데이터는 비클래스 공간(Non-Class)과 클래스 공간(Class) 두 영역으로 나뉩니다.

이 구조에서 중요한 점은 **회수 단위가 클래스 하나가 아니라 클래스로더 하나**라는 것입니다. 클래스로더가 살아 있는 동안에는 그 로더가 로드한 클래스의 메타데이터가 그대로 남습니다. 어떤 클래스가 더 이상 쓰이지 않아도, 그 클래스를 정의한 클래스로더가 GC되지 않으면 메타데이터는 회수되지 않습니다.

### 2.2 클래스 언로딩 조건은 클래스로더의 도달 가능성이다

Java SE 21 언어 명세(JLS) 12.7절은 클래스 언로딩 조건을 이렇게 규정합니다. "클래스 또는 인터페이스는 그것을 정의한 클래스로더가 가비지 컬렉터에 의해 회수될 수 있을 때에만 언로드될 수 있다. 부트스트랩 로더가 로드한 클래스와 인터페이스는 언로드될 수 없다."

표현을 바꾸면, 클래스로더 객체에 GC 루트에서 강한 참조(reference) 사슬이 닿지 않으면 그 로더와 로더가 로드한 모든 클래스가 함께 회수됩니다. 클래스로더, 로드된 클래스, 그 클래스의 인스턴스는 서로를 참조하므로 사이클을 이루지만, 사이클 자체는 GC가 수집할 수 있습니다. 문제는 **외부에서 로더를 붙잡는 강한 참조**가 남는 경우입니다.

예를 들어 클래스로더 L이 로드한 클래스 C의 정적 필드가 C의 인스턴스를 들고 있어도, 그 필드는 L의 청크와 함께 사라지므로 누수가 아닙니다. 반면 부모 클래스로더나 부트스트랩 로더가 로드한 클래스의 정적 필드, JVM 전역 레지스트리, 오래 사는 스레드가 L의 객체를 참조하면 L이 죽지 못합니다.

**표 2.1 로더를 붙잡는 참조와 아닌 참조**

| 참조 형태 | 로더를 붙잡는가 |
|---|---|
| 클래스로더, 로드된 클래스, 인스턴스 사이의 순환 참조 | 아니오. GC가 순환을 수집함 |
| 웹앱 클래스의 정적 필드가 웹앱 객체를 참조 | 아니오. 로더와 함께 사라짐 |
| 공통(부모) 클래스로더의 정적 필드나 캐시가 웹앱 객체를 참조 | 예. 누수 |
| 오래 사는 스레드의 `ThreadLocal` 값이 웹앱 객체를 참조 | 예. 누수 |
| 오래 사는 스레드의 `contextClassLoader`가 웹앱 로더를 가리킴 | 예. 누수 |
| `DriverManager`처럼 부트스트랩 로더가 들고 있는 전역 컬렉션에 등록된 객체 | 예. 누수 |
| 종료되지 않은 스레드, 닫히지 않은 `URLClassLoader` | 예. 누수 |

### 2.3 할당 실패 시 GC를 시도하고, 그래도 안 되면 OOM이 난다

Metaspace에는 `MetaspaceSize`에서 시작하는 하이워터마크(`_capacity_until_GC`)가 있습니다. OpenJDK `metaspace.cpp`를 보면, VM 초기화가 끝난 뒤 이 값은 `max(커밋된 바이트, MetaspaceSize)`로 맞춰집니다. 할당이 이 하이워터마크를 넘으려 하면 VM은 클래스를 언로드하기 위한 GC를 유도하고, GC 후에는 `MinMetaspaceFreeRatio`와 `MaxMetaspaceFreeRatio`를 기준으로 하이워터마크를 다시 계산합니다.

`MaxMetaspaceSize`가 설정되어 있으면 커밋 크기가 그 값을 넘을 수 없습니다. 할당이 실패하면 `Metaspace::allocate`는 먼저 `Universe::heap()->satisfy_failed_metadata_allocation(...)`으로 GC를 시도하고 한 번 더 할당을 시도합니다. 그래도 실패하면 `report_metadata_oome`로 넘어가 `"Metaspace"` 또는 `"Compressed class space"` 메시지로 OOM을 던집니다.

그래서 OOM 직전의 JVM은 보통 조용히 죽지 않습니다. **GC 로그에 메타데이터 할당 실패로 인한 GC가 반복되고, 클래스 언로드가 일어나지 않으면서 Metaspace가 한도까지 차오릅니다.** GC가 여러 번 돌았는데도 `OutOfMemoryError: Metaspace`가 났다면, 그 GC 동안 클래스로더가 하나도 회수되지 않았다는 뜻입니다.

또한 OOM을 던지기 전에 `report_java_out_of_memory`가 호출되므로 `-XX:+HeapDumpOnOutOfMemoryError`를 켜 두면 Metaspace OOM에서도 힙 덤프가 떨어집니다. 이 덤프에는 Metaspace 메타데이터 자체는 들어가지 않지만, 어떤 클래스로더 객체가 살아 있고 누가 그 객체를 참조하는지는 그대로 들어 있습니다. 4장에서 이 덤프를 어떻게 쓰는지 다룹니다.

G1 GC는 `-XX:+ClassUnloadingWithConcurrentMark`가 기본 `true`라 동시 마크 과정에서 클래스 언로딩을 수행합니다. GC 종류와 옵션에 따라 클래스 언로딩이 일어나는 시점이 다르므로, 실제로 언로드가 되고 있는지는 GC 로그와 Metaspace 지표로 확인하는 편이 정확합니다.

### 2.4 메타스페이스 낭비와 파편화

`jcmd`의 `VM.metaspace` 출력에는 **Waste** 섹션이 있습니다. Metaspace의 capacity는 used뿐 아니라 free, waste, overhead로 나뉩니다. 클래스로더에 준 청크 중 현재 쓰고 있는 청크의 남은 공간은 free, 다 쓴 뒤 폐기된 청크의 남은 공간은 waste, 청크 헤더는 overhead입니다. 중요한 항목은 두 가지입니다.

- **Free in chunks in use**: 로더에 할당됐지만 아직 쓰지 않은 공간입니다. 그 로더가 더 이상 클래스를 로드하지 않으면 사실상 낭비입니다.
- **In free chunks**: 해제된 청크가 재사용을 기다리며 프리리스트에 쌓여 있는 공간입니다. 클래스로더가 많이 생겼다 죽기를 반복하면 커집니다.

JDK 개발자인 Thomas Stüfe의 공개 분석 글은, 살아 있는 클래스로더 사이에 죽은 클래스로더의 청크가 끼어 있는(interleaved) 경우, 언로드된 로더의 메모리가 가상 메모리 노드 하나가 통째로 비기 전까지 OS로 반환되지 않아 커밋된 Metaspace의 상당 부분이 프리리스트에 남는 사례를 보여 줍니다. 이 글은 필자의 측정이 아니라 해당 글에 실린 예시이며, 같은 현상이 재배포가 잦은 서버나 요청마다 클래스로더를 만드는 구조에서 나타날 수 있다는 정도로 이해하면 됩니다.

---

## 3. 클래스로더 누수의 전형적인 패턴

앞 절까지의 내용을 한 문장으로 줄이면 이렇습니다. Metaspace 누수는 "클래스 하나가 안 죽는 문제"가 아니라 **"클래스로더 하나가 안 죽는 문제"** 이고, 원인은 대부분 오래 사는 객체가 클래스로더를 강한 참조로 붙잡는 것입니다. 이 절에서는 실무에서 자주 보는 다섯 가지 패턴을 정리합니다.

### 3.1 패턴 1: ThreadLocal과 오래 사는 스레드

서블릿 컨테이너의 워커 스레드는 풀로 관리되며, 웹 애플리케이션 컨텍스트보다 오래 삽니다. 애플리케이션이 요청 처리 중 `ThreadLocal`에 값을 넣고 지우지 않으면, 그 값은 워커 스레드의 `ThreadLocalMap`에 남습니다.

`ThreadLocalMap`의 key는 `ThreadLocal` 객체에 대한 약한 참조이지만, **value는 강한 참조**입니다. map 자체는 `Thread` 객체가 들고 있습니다. 그래서 value가 웹 애플리케이션 클래스의 인스턴스이면 `Thread -> ThreadLocalMap -> value -> 애플리케이션 클래스 -> 클래스로더` 사슬이 생깁니다. 스레드가 살아 있는 한 클래스로더는 회수되지 않습니다.

Apache Tomcat의 `WebappClassLoaderBase`는 이런 누수를 막기 위해 `clearReferencesThreadLocals`(기본 `true`)로 컨텍스트 종료 시 `checkThreadLocalsForLeaks()`를 수행합니다. 다만 Tomcat이 관리하지 않는 클래스로더(예: 개발 도구의 재시작 로더, 플러그인 로더, 직접 만든 로더)나 Tomcat의 검사 범위 밖 참조는 여전히 누수로 남습니다.

```java
public final class RequestContext {
    private static final ThreadLocal<UserContext> CURRENT = new ThreadLocal<>();

    public static void set(UserContext context) {
        CURRENT.set(context);
    }

    public static UserContext get() {
        return CURRENT.get();
    }

    // 요청 처리의 finally 블록에서 반드시 호출한다.
    public static void clear() {
        CURRENT.remove();
    }
}
```

> `ThreadLocal`을 `static final`로 선언한 것 자체는 누수가 아닙니다. 스레드가 오래 살고, value가 애플리케이션 객체를 참조하며, `remove()`를 부르지 않는 조합이 누수입니다.

### 3.2 패턴 2: 컨텍스트 클래스로더와 애플리케이션이 만든 스레드

Tomcat의 `JreMemoryLeakPreventionListener` 문서는 이런 문장으로 시작합니다. "JRE 코드가 컨텍스트 클래스로더를 사용해 싱글턴을 로드하면, 그 시점에 웹 애플리케이션 클래스로더가 컨텍스트 클래스로더였다면 메모리 누수가 발생합니다. 해결책은 Tomcat의 공통 클래스로더가 컨텍스트 클래스로더일 때 이 싱글턴들을 미리 초기화하는 것입니다."

정리하면, JDK 어딘가의 전역 싱글턴이 컨텍스트 클래스로더를 통해 클래스를 로드하면, 그 싱글턴이 웹 애플리케이션 클래스로더를 붙잡습니다. `DriverManager`의 첫 접근이 현재 클래스로더의 JDBC 드라이버를 로드하는 것도 같은 맥락입니다. Tomcat처럼 컨테이너가 미리 공통 로더에서 초기화해 두면 피할 수 있지만, 직접 만든 클래스로더나 임베디드 환경에서는 다시 문제가 됩니다.

애플리케이션이 직접 만든 스레드도 같은 문제를 만듭니다. `Executors.newFixedThreadPool(...)`, `new Thread(...)`, `Timer` 같은 스레드는 만들어진 스레드의 `contextClassLoader`를 물려받습니다. 부모 스레드가 웹 애플리케이션 로더를 컨텍스트 클래스로더로 가지고 있었다면, 그 스레드가 종료되지 않는 한 로더가 붙잡힙니다. Tomcat은 `ThreadLocalLeakPreventionListener`로 컨텍스트 종료 시 실행자 풀의 스레드를 갱신해 이런 누수를 줄이지만, 애플리케이션이 직접 띄운 스레드가 남으면 소용이 없습니다.

```java
// 컨텍스트 클래스로더는 try/finally로 원복한다.
ClassLoader previous = Thread.currentThread().getContextClassLoader();
try {
    Thread.currentThread().setContextClassLoader(pluginClassLoader);
    pluginLoader.load();
} finally {
    Thread.currentThread().setContextClassLoader(previous);
}
```

```java
// 애플리케이션이 만든 실행자는 종료 시 반드시 정리한다.
@PreDestroy
void shutdown() {
    executor.shutdown();
    try {
        if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

### 3.3 패턴 3: JVM 전역 레지스트리와 JDBC 드라이버

JDBC 4.0 이후 드라이버는 `META-INF/services/java.sql.Driver`를 통해 자동 등록됩니다. 첫 `DriverManager` 사용 시 현재 클래스로더가 볼 수 있는 드라이버가 로드되고, `DriverManager`는 부트스트랩 로더가 들고 있는 전역 목록에 그 `Driver` 인스턴스를 저장합니다. `Driver` 인스턴스는 자신의 클래스를 통해 웹 애플리케이션 클래스로더를 가리킵니다. 그래서 웹 애플리케이션을 멈춰도 드라이버를 등록 해제하지 않으면 로더가 살아남습니다.

Tomcat이 `JdbcLeakPrevention` 클래스를 따로 두고 웹앱 종료 시 `DriverManager`에 등록된 드라이버를 해제하는 이유가 이것입니다. 비슷한 전역 레지스트리로 `java.util.logging.LogManager`, `java.beans.Introspector` 캐시, `java.security.Security`에 추가한 프로바이더 등이 있고, Tomcat의 `JreMemoryLeakPreventionListener`는 바로 그런 지점들을 다룹니다.

```java
@PreDestroy
void deregisterJdbcDrivers() {
    ClassLoader appLoader = Thread.currentThread().getContextClassLoader();
    Enumeration<Driver> drivers = DriverManager.getDrivers();
    while (drivers.hasMoreElements()) {
        Driver driver = drivers.nextElement();
        if (driver.getClass().getClassLoader() == appLoader) {
            try {
                DriverManager.deregisterDriver(driver);
            } catch (SQLException e) {
                log.warn("JDBC 드라이버 해제 실패: {}", driver, e);
            }
        }
    }
}
```

참고로 `DriverManager.getDrivers()`는 호출한 클래스로더가 볼 수 있는 드라이버만 돌려줍니다. 위 코드는 애플리케이션 클래스에서 호출하므로 애플리케이션 로더가 로드한 드라이버만 골라 해제합니다.

### 3.4 패턴 4: 동적 클래스 생성과 클래스로더 캐시

CGLIB, ByteBuddy 같은 프록시 생성 라이브러리, Groovy 같은 스크립트 엔진, 표현식(SpEL) 평가, JSP 컴파일은 실행 중에 클래스를 새로 만듭니다. 그 자체는 정상이고 한 번 만든 클래스를 재사용하면 문제가 없습니다. 문제는 **요청이나 테넌트, 스크립트마다 새 클래스로더를 만들고 그것을 캐시에 계속 쌓는 구조**입니다. 새 로더마다 클래스가 로드되므로 Metaspace는 로더 수에 비례해 늘어납니다.

Spring Boot의 개발 도구(devtools)도 이 구조를 씁니다. Spring Boot 문서에 따르면 devtools의 자동 재시작은 두 개의 클래스로더를 사용합니다. 바뀌지 않는 클래스(서드파티 jar 등)는 base 클래스로더에, 개발 중인 클래스는 restart 클래스로더에 로드합니다. 재시작할 때 restart 클래스로더는 버리고 새로 만듭니다. 문서는 패키징된 애플리케이션에서는 devtools가 자동으로 비활성화되고, 운영 환경에서 `spring.devtools.restart.enabled=true`로 강제로 켜면 보안 위험이 있으니 켜지 말라고 경고합니다. 개발 중 재시작을 반복하는데 Metaspace가 계속 늘어난다면, base 클래스로더나 스레드, 캐시가 이전 restart 클래스로더를 붙잡고 있을 가능성을 먼저 봐야 합니다.

캐시의 key로 `Class`를 쓰는 경우도 주의해야 합니다. `WeakHashMap<Class<?>, Metadata>`는 key가 약한 참조라 안전해 보이지만, **value가 key인 클래스(또는 그 인스턴스)를 참조하면** entry가 지워지지 않아 누수가 됩니다. 이럴 때는 `ClassValue`를 쓰는 편이 안전합니다. `ClassValue`는 값을 `Class` 객체 자체에 붙이므로 클래스가 언로드되면 값도 함께 사라집니다.

```java
public final class BeanMetadataCache {
    private static final ClassValue<BeanMetadata> CACHE = new ClassValue<>() {
        @Override
        protected BeanMetadata computeValue(Class<?> type) {
            return BeanMetadata.inspect(type);
        }
    };

    public static BeanMetadata get(Class<?> type) {
        return CACHE.get(type);
    }
}
```

```java
// 플러그인 로더는 재사용하고, 다 쓰면 반드시 닫는다.
try (URLClassLoader pluginLoader =
         new URLClassLoader(pluginJarUrls, Thread.currentThread().getContextClassLoader())) {
    runPlugin(pluginLoader);
}
```

### 3.5 패턴 5: 끝나지 않는 스레드와 남겨진 실행자

3.2절과 겹치지만 따로 기억할 만합니다. 애플리케이션이 만든 스레드가 `Thread` 객체로 계속 살아 있으면, 그 스레드가 물려받은 `contextClassLoader`와 그 스레드의 `ThreadLocalMap`이 함께 로더를 붙잡습니다. 스레드풀을 쓰고 `shutdown()`을 부르지 않거나, `Timer`를 취소하지 않거나, 논리적으로 끝나야 할 스레드가 무한 루프에 빠진 경우가 여기에 해당합니다. 데몬 스레드로 바꾸는 것은 프로세스 종료를 막지 않을 뿐, 누수를 없애지는 못합니다.

**표 3.1 클래스로더 누수 패턴 요약**

| 패턴 | 대표 사례 | 붙잡는 참조 | 처방 |
|---|---|---|---|
| ThreadLocal | 풀 스레드에 요청 컨텍스트 저장 | Thread의 ThreadLocalMap value | finally에서 `remove()` |
| 컨텍스트 클래스로더 | 워커 스레드, JVM 전역 싱글턴 초기화 | Thread의 contextClassLoader, 부트스트랩 로더의 싱글턴 | 원복, 공통 로더에서 초기화 |
| 전역 레지스트리 | DriverManager, LogManager, Security provider | 부트스트랩 로더 클래스의 정적 컬렉션 | 종료 시 등록 해제 |
| 동적 클래스 생성 | 요청마다 새 ClassLoader, 스크립트 캐시 없음 | Map이나 필드에 남은 로더 | 로더 재사용, 상한, `close()` |
| 스레드 미종료 | Executor, Timer, 무한 루프 스레드 | 살아 있는 Thread 객체 | `@PreDestroy`에서 shutdown |

### 3.6 Spring Boot에서 특히 봐야 할 곳

Spring Boot가 만드는 일반적인 실행 jar는 프로세스가 하나이고, 재시작은 프로세스 교체라서 Metaspace가 프로세스 안에서 계속 쌓이는 일은 드뭅니다. 그런데도 Metaspace가 오른다면 다음을 의심합니다.

- 개발 환경의 devtools 재시작을 반복하는 경우
- 스크립트 엔진, 표현식, 플러그인 구조처럼 실행 중에 클래스를 만드는 기능
- `URLClassLoader`나 커스텀 클래스로더를 만들어 캐시에 보관하는 코드
- 서드파티 라이브러리의 정적 캐시가 애플리케이션 객체를 key로 들고 있는 경우

Spring Boot Actuator와 Micrometer를 쓴다면 `jvm.memory.used` 메트릭에서 `Metaspace`, `Compressed Class Space` 같은 메모리 풀 사용량을 볼 수 있고, `jvm.classes.loaded`와 `jvm.classes.unloaded` 추이로 로드된 클래스가 줄지 않는지도 볼 수 있습니다. 로드된 클래스 수가 계속 늘고 언로드 수가 그대로라면 클래스로더 누수를 의심할 근거가 됩니다.

---

## 4. 진단 절차: 어디서부터 무엇을 보나

### 4.1 전체 순서

진단은 아래 순서로 좁혀 갑니다. 1단계와 2단계만으로 누수인지 정상 증가인지 상당 부분 갈립니다.

1. 에러 메시지 원문과 프로세스 종료 코드를 확인합니다. `Metaspace`, `Compressed class space`, `Java heap space` 중 무엇인지, 컨테이너가 137로 죽였는지 봅니다.
2. `jstat`과 `jcmd VM.metaspace`로 현재 Metaspace의 used, committed, 로더 수를 봅니다.
3. 시간에 따라 계속 오르는지, GC 후에도 내려가지 않는지 확인합니다.
4. `VM.metaspace show-loaders`와 `GC.class_histogram`으로 어떤 클래스로더가 범인인지 좁힙니다.
5. 힙 덤프와 Eclipse MAT로 그 로더를 붙잡고 있는 참조 사슬을 찾습니다.
6. 누수를 고치고, `MaxMetaspaceSize`와 모니터링을 안전장치로 설정합니다.

### 4.2 1단계: 에러 메시지와 종료 코드

가장 먼저 로그에서 OOM 메시지 원문을 확인합니다. 전형적인 형태는 다음과 같습니다.

```text
Exception in thread "http-nio-8080-exec-7" java.lang.OutOfMemoryError: Metaspace
```

메시지가 `Metaspace`인지 `Compressed class space`인지에 따라 볼 지표가 달라집니다(표 1.2 참고). 프로세스가 아무 로그 없이 끝났다면 컨테이너 종료 코드를 봅니다. 137이면 컨테이너 런타임이 메모리 한도로 프로세스를 종료한 것이고, 이때는 JVM이 OOM을 던지기 전에 힙 밖 메모리가 한도를 넘었을 수 있습니다.

`-XX:+HeapDumpOnOutOfMemoryError`를 켜 두었다면 Metaspace OOM에서도 힙 덤프가 생성됩니다. 앞서 말했듯 이 덤프에는 Metaspace 메타데이터가 들어 있지 않지만, 클래스로더 객체와 클래스 객체, 그들을 참조하는 힙 객체는 그대로 들어 있으므로 4.5절에서 누수 원인을 찾는 데 씁니다.

### 4.3 2단계: 지표 확인 (`jstat`, `jcmd VM.metaspace`)

`jstat`은 Metaspace 관련 열을 함께 보여 줍니다. JDK 21 `jstat` 문서 기준으로 `MC`는 Metaspace 커밋 크기, `MU`는 Metaspace 사용량, `CCSC`는 압축 클래스 공간 커밋 크기, `CCSU`는 압축 클래스 공간 사용량입니다(단위 KB).

```bash
jstat -gc 12345 1000
```

```text
    MC        MU     CCSC      CCSU    YGC     YGCT    FGC    FGCT     GCT
 53248.0   50120.3   5120.0    4700.1    142    1.820     6    0.910    2.730
```

위 출력은 형식을 보여 주기 위한 예시입니다. `MC`와 `MU`가 시간이 지나며 계단식으로 오르고, GC가 지나가도 `MU`가 거의 줄지 않으면 클래스로더가 회수되지 않고 있다는 신호입니다.

더 자세한 내용은 JDK 11부터 제공되는 `jcmd <pid> VM.metaspace`로 봅니다. 이 명령은 `Total Usage`, `Virtual space`, `Waste` 같은 구역으로 나눠 Metaspace 상태를 보여 줍니다.

```bash
jcmd 12345 VM.metaspace
```

```text
Total Usage ( 412 loaders):

  Non-Class: 1350 chunks, 28.40 MB capacity, 26.90 MB ( 95%) used, 1.42 MB ( 5%) free, 1.20 KB ( <1%) waste, 91.00 KB ( <1%) overhead
      Class:  480 chunks,  9.20 MB capacity,  7.80 MB ( 85%) used, 1.35 MB ( 15%) free, 0 bytes ( 0%) waste, 40.00 KB ( <1%) overhead
       Both: 1830 chunks, 37.60 MB capacity, 34.70 MB ( 92%) used, 2.77 MB (  7%) free, 1.20 KB ( <1%) waste, 131.00 KB ( <1%) overhead

Virtual space:
  Non-class space:       40.00 MB reserved,      29.00 MB ( 72%) committed
      Class space:     1024.00 MB reserved,      10.00 MB (  1%) committed
             Both:     1064.00 MB reserved,      39.00 MB (  4%) committed

Waste (percentages refer to total committed size 39.00 MB):
              Committed unused:    512.00 KB (  1%)
        Waste in chunks in use:      1.20 KB ( <1%)
         Free in chunks in use:      2.77 MB (  7%)
     Overhead in chunks in use:    131.00 KB ( <1%)
                In free chunks:       0 bytes (  0%)
```

위 출력 역시 형식 설명용 예시이며 실제 측정값이 아닙니다. 읽는 순서는 이렇습니다.

- **Total Usage ( N loaders)** 의 로더 수가 시간에 따라 늘어나는지 봅니다. 로더 수가 계속 늘면 어딘가에서 클래스로더가 새로 만들어지고 있다는 뜻입니다.
- `Non-Class`, `Class`, `Both` 줄에서 used와 capacity를 봅니다. `Class`가 가득 차면 `Compressed class space` OOM 쪽이고, `Non-Class`가 주로 늘면 일반 `Metaspace` OOM 쪽입니다.
- **Virtual space**의 reserved와 committed에서 실제 OS에 커밋된 양을 봅니다. `Class space`의 reserved는 `CompressedClassSpaceSize`(기본 1GB)만큼 크게 잡혀 있지만 committed는 필요한 만큼만 커집니다.
- **Waste**에서 `Free in chunks in use`와 `In free chunks`가 크면 누수보다 파편화나 청크 낭비 문제일 수 있습니다.
- 출력 끝의 `MaxMetaspaceSize`와 `CompressedClassSpaceSize`로 현재 적용된 한도를 확인합니다.

### 4.4 3단계: 범인 클래스로더 찾기

로더 수가 비정상적으로 많다면 `show-loaders` 옵션으로 로더별 사용량과 로드한 클래스를 봅니다. 출력은 로더(정확히는 `ClassLoaderData`)마다 주소, 로더 이름과 클래스, 로드한 클래스 목록, 청크 사용량을 보여 줍니다.

```bash
jcmd 12345 VM.metaspace show-loaders show-classes
```

```text
Usage per loader:

   1: CLD 0x0000000002feada0: "app" instance of jdk.internal.loader.ClassLoaders$AppClassLoader
      Loaded classes:
         ...
      -total-: 412 classes (395 instance classes, 17 array classes).

  37: CLD 0x0000000008f55730: "plugin-7" instance of com.example.plugin.PluginClassLoader
      Loaded classes:
         1: com.example.plugin.Foo
         ...
      -total-: 1284 classes (1270 instance classes, 14 array classes).
```

(위 출력은 형식 설명용 예시입니다.)

같은 이름의 클래스로더가 여러 개 보이면 그 중 하나가 누수된 이전 세대일 가능성이 큽니다. 예를 들어 어떤 플러그인 로더가 하나여야 하는데 여러 주소로 계속 나타나거나, 재시작 로더 인스턴스가 쌓여 있다면 그 로더를 만드는 코드와 버리는 코드를 봅니다.

다음 명령도 함께 씁니다.

- `jcmd <pid> VM.classloaders show-classes`: 클래스로더 계층 구조와 각 로더가 로드한 클래스를 트리로 보여 줍니다.
- `jcmd <pid> VM.classloader_stats`: 모든 클래스로더의 통계를 출력합니다.
- `jcmd <pid> GC.class_histogram | grep -i ClassLoader`: 힙에 있는 클래스로더 객체의 클래스별 개수를 봅니다. 같은 로더 클래스의 인스턴스가 수십, 수백 개면 누수 신호입니다.
- `jmap -clstats <pid>`: JDK 문서에 따르면 힙의 클래스로더 통계를 출력합니다. 전체 힙 덤프를 뜨지 않고 로더별 클래스 수와 크기를 볼 때 유용합니다.

> `jcmd GC.class_stats`는 JDK 14에서 deprecated 되고 JDK 15에서 제거됐습니다(JDK-8235334, JDK-8232759). 예전 자료에 이 명령이 나오면 `VM.metaspace`와 `GC.class_histogram`으로 대체해 읽어야 합니다.

**표 4.1 진단 도구별 용도**

| 도구 | 보여 주는 것 | 주의점 |
|---|---|---|
| `jstat -gc` | MC, MU, CCSC, CCSU 추이 | 순간값이라 추이를 봐야 함 |
| `jcmd VM.metaspace` | 전체 사용량, 가상 공간, 낭비, 로더 수 | 전체 로더를 순회하므로 부하 있음 |
| `jcmd VM.metaspace show-loaders show-classes` | 로더별 클래스와 청크 사용량 | 출력이 매우 길 수 있음 |
| `jcmd VM.classloaders show-classes` | 클래스로더 계층 | 로더 객체와 로더 데이터의 관계 파악용 |
| `jcmd GC.class_histogram` | 힙 내 클래스별 인스턴스 수 | 로더 인스턴스 수를 셀 때 유용 |
| `jmap -clstats` | 클래스로더별 통계 | 전체 힙 덤프 없이 확인 |
| `jcmd GC.heap_dump` | 힙 덤프 파일 | Metaspace 메타데이터 자체는 없지만 참조 사슬은 보임 |
| `jcmd VM.native_memory summary` | 서브시스템별 네이티브 메모리 | `-XX:NativeMemoryTracking=summary`를 시작 옵션으로 켜야 함 |

### 4.5 4단계: 힙 덤프와 MAT로 참조 사슬 추적하기

로더 인스턴스 하나를 의심하게 되면 그 로더가 왜 살아 있는지 찾아야 합니다. 실시간 서버라면 `jcmd <pid> GC.heap_dump /tmp/heap.hprof`로 힙 덤프를 뜨고, Eclipse MAT 같은 분석 도구로 엽니다. OOM이 났다면 `-XX:+HeapDumpOnOutOfMemoryError`로 자동 생성된 덤프를 그대로 씁니다.

MAT에서 하는 일은 다음과 같습니다.

- 클래스로더 인스턴스(예: `PluginClassLoader`나 `RestartClassLoader`)를 찾아 **Path to GC Roots**를 봅니다. weak reference와 soft reference는 제외하고 strong reference만 따라갑니다.
- 또는 누수된 클래스 중 하나를 고른 뒤, 그 클래스를 로드한 클래스로더까지 올라가 뿌리를 찾습니다.
- 자주 나오는 뿌리는 `Thread`의 `threadLocals`와 `contextClassLoader`, `DriverManager`의 `registeredDrivers`, 부모 클래스로더 클래스의 정적 컬렉션입니다.

`-XX:NativeMemoryTracking=summary`를 시작 옵션으로 켜 둔 서버라면 `jcmd <pid> VM.native_memory summary`로 네이티브 메모리 서브시스템별 사용량을 볼 수 있습니다. JDK 21 `java` 명령 문서에 따르면 `summary` 모드는 Java heap, class, code, thread 같은 서브시스템 단위로 추적합니다. 여기서 **Class** 항목이 Metaspace에 해당하고 Java Heap과 분리되어 표시됩니다. 다만 NMT는 VM 시작 시 켜야 하고 그 자체로 메모리와 성능 오버헤드가 있으므로, 운영 서버에서 새로 켤 때는 그 비용을 먼저 고려해야 합니다.

### 4.6 GC 로그로 언로딩이 되는지 확인하기

JDK 9 이상의 통합 로깅(unified logging)에서는 다음 옵션으로 클래스 언로딩과 Metaspace 변화를 기록할 수 있습니다.

- `-Xlog:gc+metaspace=info`: GC가 일어날 때마다 `Metaspace: <used>K(<committed>K)-><used>K(<committed>K)` 형태로 변경을 남깁니다. OpenJDK 소스의 형식(`%s: %zuK(%zuK)->%zuK(%zuK)`)에 따르면 앞이 GC 전 used와 committed, 뒤가 GC 후 used와 committed입니다. 압축 클래스 포인터를 쓰면 `NonClass`, `Class` 줄도 함께 남습니다.
- `-Xlog:class+unload=info`: 클래스가 언로드될 때마다 `unloading class <클래스 이름> <주소>` 줄을 남깁니다.

GC가 돌았는데 Metaspace committed가 줄지 않고 언로드 로그도 없다면, 그 GC에서 클래스로더가 하나도 죽지 않았다는 뜻입니다. 반대로 특정 클래스가 계속 `unloading class`로 찍히는데도 로더 수가 줄지 않는다면, 언로드되지 않는 다른 클래스로더가 남아 있는 것입니다.

---

## 5. 설정 점검과 해결

### 5.1 `MaxMetaspaceSize`는 누수 해결책이 아니라 안전장치다

먼저 짚을 점은 **`MaxMetaspaceSize`를 늘리거나 정하는 것만으로는 원인이 사라지지 않는다**는 것입니다. 누수가 있으면 한도를 늘려도 결국 다시 닿습니다. 반대로 한도를 너무 작게 잡으면 정상 동작에 필요한 메타데이터까지 부족해져 OOM이 빨라집니다.

그럼에도 `MaxMetaspaceSize`를 정하는 편이 낫습니다. 한도가 없으면 컨테이너나 호스트의 메모리가 바닥날 때까지 자라고, JVM이 OOM 메시지와 힙 덤프를 남기지 못한 채 프로세스가 종료(exit code 137)될 수 있기 때문입니다. 한도를 두면 JVM이 OOM을 던지며 덤프를 남기고, 문제를 알아채기 쉬워집니다.

값은 안정적으로 운영한 뒤의 `VM.metaspace` committed 값과 로더 수를 기준으로 잡는 편이 좋습니다. 예를 들어 안정 상태의 committed가 180MB이고 클래스로더 수가 더 이상 늘지 않는다면, 여유를 붙여 256MB 정도로 잡고 그 80% 근처에서 알림을 울리게 합니다. 정확한 기준값은 애플리케이션마다 다르므로 JDK 8 가이드도 `MetaspaceSize`에 대해 "애플리케이션에 따라 다르며 일반적인 지침이 없다"고 말합니다.

```bash
java -XX:MaxMetaspaceSize=256m \
     -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/var/log/app \
     -Xlog:gc*,class+unload=info:file=/var/log/app/gc.log:time,uptime:filecount=5,filesize=20m \
     -jar app.jar
```

`-XX:HeapDumpPath`에 디렉터리를 주면 그 디렉터리에 `java_pid<pid>.hprof` 이름으로 덤프가 생성되므로, 컨테이너에서 쓴다면 해당 경로가 쓰기 가능하고 용량 여유가 있는지 확인해야 합니다. `-Xlog` 파일 경로도 마찬가지입니다.

**표 5.1 컨테이너 메모리 예산에 들어가는 항목**

| 영역 | 관련 옵션 | 기본값 (JDK 21 문서 기준) |
|---|---|---|
| Java 힙 | `-Xmx`, `-XX:MaxRAMPercentage` | MaxRAM의 25% |
| 클래스 메타데이터 | `-XX:MaxMetaspaceSize` | 무제한 |
| 압축 클래스 공간 | `-XX:CompressedClassSpaceSize` | 1GB 예약, 필요한 만큼 커밋 |
| JIT 코드 캐시 | `-XX:ReservedCodeCacheSize` | 240MB (TieredCompilation 끄면 48MB) |
| 스레드 스택 | `-Xss`, `-XX:ThreadStackSize` | 플랫폼 기본값 |
| 다이렉트 버퍼 | `-XX:MaxDirectMemorySize` | 지정하지 않으면 JVM이 자동으로 결정 |
| GC 내부 구조와 기타 네이티브 메모리 | | |

컨테이너 메모리 한도가 힙 크기와 비슷하게 잡혀 있다면, 힙이 다 차기 전에 Metaspace와 코드 캐시, 스레드 스택 때문에 컨테이너가 먼저 OOMKilled로 죽습니다. 컨테이너 한도는 이 표의 항목을 모두 더한 값보다 여유 있게 잡아야 합니다.

### 5.2 `MetaspaceSize`와 비율 옵션은 어떻게 만져야 하나

`-XX:MetaspaceSize`는 첫 GC 임계값일 뿐이므로, 보통은 기본값을 그대로 두어도 됩니다. 이 값을 높이면 초반의 메타데이터 GC가 줄어들 뿐 상한이 커지지 않습니다. 반대로 너무 낮추면 애플리케이션 시작 직후 Metaspace GC가 자주 일어납니다. JDK 8 가이드의 표현을 빌리면 "Metaspace에 할당되는 메타데이터 양은 애플리케이션에 따라 다르고, MetaspaceSize 선택에 대한 일반적인 지침은 없다"입니다.

`-XX:MinMetaspaceFreeRatio`와 `-XX:MaxMetaspaceFreeRatio`는 GC 후 남은 공간 비율을 보고 하이워터마크를 조정하는 기준입니다. 기본값 40과 70은 GC와 Metaspace 확장 사이의 균형을 맞추기 위한 값이고, 특별한 이유가 없다면 바꾸지 않는 편이 좋습니다.

> `MetaspaceSize`를 `MaxMetaspaceSize`와 같은 값으로 맞추는 설정을 종종 봅니다. 이렇게 하면 시작하자마자 Metaspace를 한도까지 채우도록 압박하는 것과 같으므로 권하지 않습니다.

### 5.3 `Compressed class space` OOM과 `CompressedClassSpaceSize`

`OutOfMemoryError: Compressed class space`는 클래스 공간만 따로 가득 찼다는 뜻입니다. 압축 클래스 포인터를 쓰는 JVM이라면 클래스 공간은 `CompressedClassSpaceSize`(기본 1GB)만큼 예약되고 필요한 만큼 커밋됩니다. `MaxMetaspaceSize`를 1GB보다 작게 잡으면 HotSpot이 `CompressedClassSpaceSize`를 줄이므로, 한도를 작게 잡은 서버에서는 클래스 공간이 먼저 닿을 수 있습니다.

대응은 원인에 따라 다릅니다.

- 클래스로더 수가 계속 늘고 있다면 먼저 누수를 고칩니다. `CompressedClassSpaceSize`만 늘리면 시간을 벌 뿐입니다.
- 정상적으로 많은 클래스를 로드하는 애플리케이션이라면 `MaxMetaspaceSize`와 함께 `CompressedClassSpaceSize`를 조정합니다. 예를 들어 `-XX:CompressedClassSpaceSize=512m`처럼 명시할 수 있습니다.
- 압축 oops가 꺼진 JVM에서는 압축 클래스 공간 자체가 쓰이지 않으므로 이 메시지가 나오지 않습니다. JDK 21 문서에 따르면 압축 oops는 기본 활성화이고 적용 범위는 기본 32GB이나, `-XX:ObjectAlignmentInBytes` 조정 등으로 더 큰 힙에서도 쓸 수 있습니다.

### 5.4 코드에서 누수 고치기 체크리스트

1. `ThreadLocal` 값은 요청 처리의 `finally` 블록에서 `remove()`로 지웁니다. 값을 새로 넣기 전에 이전 값을 지우는 것도 방법입니다.
2. `contextClassLoader`를 바꿨으면 `try/finally`로 원래 로더를 되돌립니다.
3. 애플리케이션이 만든 `ExecutorService`, `Timer`, 스레드는 종료 시점(`@PreDestroy`, `DisposableBean`, `ApplicationListener<ContextClosedEvent>`)에 반드시 정리합니다.
4. `DriverManager`에 등록한 JDBC 드라이버, `Security.addProvider`로 추가한 프로바이더, `LogManager`에 남긴 핸들러 등 전역 레지스트리에 등록한 것을 해제합니다.
5. `URLClassLoader`나 커스텀 클래스로더는 재사용하고, 다 쓰면 `close()`로 닫습니다. 요청마다 새 로더를 만들지 않습니다.
6. 스크립트나 표현식, 프록시 클래스는 한 번 만든 결과를 재사용하고 캐시 크기에 상한을 둡니다.
7. `Class`를 key로 하는 캐시는 `ClassValue`를 쓰거나, value가 key를 참조하지 않도록 설계합니다.
8. 부모(공통) 클래스로더가 로드한 클래스의 정적 필드에 애플리케이션 객체를 저장하지 않습니다.

### 5.5 재발 방지 모니터링

누수를 고친 뒤에는 같은 문제가 다시 생기지 않도록 지표를 봅니다.

- `jvm.memory.used`에서 `Metaspace` 풀의 사용량을 `MaxMetaspaceSize`의 70~80% 기준으로 알림을 겁니다.
- `jvm.classes.loaded`와 `jvm.classes.unloaded`를 함께 봅니다. 로드 수는 오르는데 언로드 수가 거의 늘지 않으면 클래스로더 누수를 의심합니다.
- 배포 후에는 `jcmd VM.metaspace`의 로더 수를 이전 배포와 비교합니다. 로더 수가 배포마다 누적되면 재시작이나 재배포 경로에 누수가 있습니다.
- GC 로그에 `-Xlog:class+unload=info`를 남겨 두면, 언로드가 실제로 일어나는지 사후에 확인할 수 있습니다.

---

## 6. 정리

- `OutOfMemoryError: Metaspace`는 힙 부족이 아니라 **네이티브 메모리의 클래스 메타데이터** 부족입니다. JDK 8의 JEP 122로 PermGen이 사라지고 Metaspace가 그 자리를 대신했습니다.
- 메시지가 `Metaspace`면 전체 메타데이터나 `MaxMetaspaceSize` 한도, `Compressed class space`면 압축 클래스 포인터가 쓰는 클래스 공간(`CompressedClassSpaceSize`, 기본 1GB) 한도에 닿은 것입니다.
- `MetaspaceSize`는 첫 GC를 유도하는 하이워터마크이고, `MaxMetaspaceSize`는 커밋 상한입니다. `MaxMetaspaceSize`는 누수 해결책이 아니라 안전장치로, 안정 운영 후 측정한 값에 여유를 붙여 잡습니다.
- Metaspace는 클래스로더 단위로 할당되고, JLS 12.7에 따라 클래스는 정의한 클래스로더가 GC될 수 있을 때만 언로드됩니다. 누수는 곧 **클래스로더 하나가 강한 참조로 붙잡히는 문제**입니다.
- 전형적인 원인은 ThreadLocal과 풀 스레드, contextClassLoader, JDBC 드라이버 같은 전역 레지스트리, 요청마다 만드는 클래스로더, 끝나지 않는 스레드입니다.
- 진단은 `jstat -gc`의 MC, MU와 `jcmd VM.metaspace`, `show-loaders`, `GC.class_histogram`으로 좁히고, `GC.heap_dump`와 MAT의 Path to GC Roots로 붙잡는 참조를 확인합니다. GC 로그의 `gc+metaspace`와 `class+unload`로 언로드 여부를 함께 봅니다.

> 진단 순서를 한 줄로 줄이면 이렇습니다. 메시지가 `Metaspace`인지 `Compressed class space`인지 가르고, `jcmd VM.metaspace`로 로더 수와 used 추이를 보고, `show-loaders`와 힙 덤프로 붙잡힌 로더를 찾은 뒤, 그 로더를 만든 코드에서 참조를 끊습니다. 한도 설정은 그다음입니다.

### 참고 문서

- JEP 122: Remove the Permanent Generation: `https://openjdk.org/jeps/122`
- Java SE 21 Language Specification 12.7, Unloading of Classes and Interfaces: `https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html`
- Java SE 8 HotSpot GC Tuning Guide, Considerations (Metaspace): `https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/considerations.html`
- Java SE 21 `java` Command (`-XX:MaxMetaspaceSize`, `-XX:NativeMemoryTracking`, `-XX:MaxRAMPercentage`, `-XX:ReservedCodeCacheSize`, `-XX:UseCompressedOops`): `https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html`
- Java SE 8 `java` Command (`-XX:MetaspaceSize`, `-XX:MaxMetaspaceSize`): `https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html`
- Java SE 21 `jcmd` Command (`VM.metaspace`, `VM.classloaders`, `VM.classloader_stats`, `GC.class_histogram`, `GC.heap_dump`, `VM.native_memory`): `https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html`
- Java SE 21 `jstat` Command (MC, MU, CCSC, CCSU): `https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstat.html`
- Java SE 21 `jmap` Command (`-clstats`): `https://docs.oracle.com/en/java/javase/21/docs/specs/man/jmap.html`
- OpenJDK `src/hotspot/share/runtime/globals.hpp` (MetaspaceSize, MaxMetaspaceSize, CompressedClassSpaceSize, MinMetaspaceFreeRatio, MaxMetaspaceFreeRatio): `https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/globals.hpp`
- OpenJDK `src/hotspot/share/memory/metaspace.cpp` (Metaspace 할당, OOM 보고, 클래스 공간 조정): `https://github.com/openjdk/jdk/blob/master/src/hotspot/share/memory/metaspace.cpp`
- OpenJDK `src/hotspot/share/memory/universe.cpp` (OOM 메시지 문자열): `https://github.com/openjdk/jdk/blob/master/src/hotspot/share/memory/universe.cpp`
- OpenJDK `src/hotspot/share/utilities/debug.cpp` (report_java_out_of_memory, HeapDumpOnOutOfMemoryError): `https://github.com/openjdk/jdk/blob/master/src/hotspot/share/utilities/debug.cpp`
- OpenJDK `src/hotspot/share/gc/g1/g1_globals.hpp` (ClassUnloadingWithConcurrentMark): `https://github.com/openjdk/jdk/blob/master/src/hotspot/share/gc/g1/g1_globals.hpp`
- JDK-8198553: jcmd: separate Metaspace statistics from NMT (VM.metaspace 도입): `https://bugs.openjdk.org/browse/JDK-8198553`
- JDK-8201572: Improve Metaspace reporting (VM.metaspace 확장): `https://bugs.openjdk.org/browse/JDK-8201572`
- JDK-8235334: Deprecate jcmd GC.class_stats: `https://bugs.openjdk.org/browse/JDK-8235334`
- JDK-8232759: Remove GC.class_stats: `https://bugs.openjdk.org/browse/JDK-8232759`
- Thomas Stüfe, Analyze Metaspace with jcmd VM.metaspace: `https://stuefe.de/posts/metaspace/analyze-metaspace-with-jcmd/`
- Thomas Stüfe, Analyze class loader footprint with jcmd: `https://stuefe.de/posts/metaspace/analyze-classloader-footprint-with-jcmd/`
- Apache Tomcat `JreMemoryLeakPreventionListener`: `https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/core/JreMemoryLeakPreventionListener.java`
- Apache Tomcat `JdbcLeakPrevention`: `https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/loader/JdbcLeakPrevention.java`
- Apache Tomcat `WebappClassLoaderBase` (clearReferencesThreadLocals): `https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/loader/WebappClassLoaderBase.java`
- Apache Tomcat `ThreadLocalLeakPreventionListener`: `https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/core/ThreadLocalLeakPreventionListener.java`
- Spring Boot Reference, Development-time Services (devtools restart classloaders): `https://docs.spring.io/spring-boot/reference/using/devtools.html`
- Micrometer JvmMemoryMetrics / ClassLoaderMetrics (`jvm.memory.used`, `jvm.classes.loaded`): `https://github.com/micrometer-metrics/micrometer/tree/main/micrometer-core/src/main/java/io/micrometer/core/instrument/binder/jvm`
- 관련 글: Java 심화 Java 24 Virtual Thread(JEP 491): `https://find-marshmello.tistory.com/304`
- 관련 글: 실전 삽질 7편 OOM의 늪, 힙 덤프와 메모리 누수 추적: `https://find-marshmello.tistory.com/267`
- 관련 글: G1 GC 관리 항목별 Default 값 및 권장 설정: `https://find-marshmello.tistory.com/92`
