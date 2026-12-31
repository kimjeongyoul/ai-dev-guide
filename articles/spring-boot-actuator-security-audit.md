# [보안 심화] Spring Boot Actuator 노출 점검: heapdump·env로 자격 증명이 새는 경로와 보안 설정

운영 중인 Spring Boot 서비스에서 `GET /actuator/heapdump` 한 번이면 수백 MB 크기의 HPROF 파일이 그대로 내려옵니다. 그 파일에는 DataSource 비밀번호, JWT 서명 키, 세션 ID, 요청 본문과 Authorization 헤더처럼 애플리케이션 메모리에 올라가 있던 문자열이 고스란히 들어 있습니다. `/actuator/env`는 기본값에서 값을 `******`로 가리지만, 속성 이름과 설정 파일 경로, 환경 변수 이름은 그대로 보여 주고 `show-values`를 한 번 바꾸면 값까지 열립니다.

많은 장애 대응 문서가 "필요하면 `/actuator`를 열어서 확인하세요"에서 끝납니다. 문제는 그 한 줄이 배포 설정에 남는 순간이고, 그다음에는 앞단 프록시의 경로 규칙, 커스텀 `SecurityFilterChain`, 별도 management 포트 중 어느 한 곳만 어긋나도 인증 없이 힙 전체를 내려받을 수 있다는 점입니다.

본 아티클에서는 Spring Boot 4.2.1 기준으로 접근(access)과 노출(exposure)이 어떻게 다른 두 스위치인지, heapdump와 env·configprops가 각각 어떤 경로로 자격 증명을 흘리는지, 커스텀 `SecurityFilterChain`과 앞단 프록시가 어떤 식으로 그 빗장을 풀어 버리는지, 그리고 공개 주소에서 확인할 수 있는 점검 절차와 기준 설정을 분석합니다.

이 글의 근거는 2027-01-01에 확인한 Spring Boot 4.2.1 공식 문서(Endpoints, Monitoring and Management Over HTTP, Actuator How-to, Actuator REST API)와 v4.2.1 소스(`HeapDumpWebEndpoint`, `EnvironmentEndpoint`, `Sanitizer`, `Show`, `SanitizingFunction`, `PropertiesEndpointAccessResolver`, `ManagementWebSecurityAutoConfiguration`, `EndpointRequest`), Spring Boot 3.0 마이그레이션 가이드, 3.5 릴리스 노트, 4.0 마이그레이션 가이드, Spring Cloud Commons 문서, CVE-2022-22947 공개 자료와 OWASP 기준입니다. 필자가 취약한 서버를 띄워 공격을 재현하거나 부하 시험을 한 결과는 아니며, 본문의 응답 예시와 설정은 문서와 소스에 기반한 예시입니다.

---

## 1. Actuator 노출을 이해하는 두 개의 스위치

### 1.1 접근(access)과 노출(exposure)은 다른 결정이다

Spring Boot 문서는 엔드포인트가 사용 가능(available)해지는 조건을 두 가지로 나눕니다. 첫째, 그 엔드포인트에 대한 접근이 허용되어야 하고, 둘째, HTTP나 JMX로 노출되어야 합니다. 이 두 조건은 서로 다른 프로퍼티가 담당합니다.

접근은 `management.endpoint.<id>.access`로 정합니다. 값은 `none`, `read-only`, `unrestricted` 세 가지입니다. 기본값은 엔드포인트마다 다르며, 문서는 `shutdown`과 `heapdump`를 제외한 모든 엔드포인트가 기본적으로 `unrestricted`라고 명시합니다. 즉 `heapdump`와 `shutdown`은 4.2.1 기준으로 기본값이 이미 `none`입니다.

노출은 `management.endpoints.web.exposure.include`와 `management.endpoints.jmx.exposure.include`로 정합니다. 두 프로퍼티의 기본값은 모두 `health`입니다. 나머지 엔드포인트는 접근이 허용되어 있어도 노출 목록에 없으면 HTTP로는 응답하지 않습니다. 반대로 노출 목록에 넣었더라도 접근이 `none`이면 엔드포인트 자체가 애플리케이션 컨텍스트에서 제거됩니다.

| 프로퍼티 | 4.2.1 기본값 | 하는 일 |
| --- | --- | --- |
| `management.endpoints.web.exposure.include` | `health` | HTTP로 노출할 엔드포인트 ID 목록. `*`는 전체 |
| `management.endpoints.web.exposure.exclude` | 비어 있음 | 노출에서 제외할 ID. `include`보다 우선 |
| `management.endpoints.jmx.exposure.include` | `health` | JMX로 노출할 ID 목록 |
| `management.endpoint.<id>.access` | 엔드포인트별 기본값. `shutdown`, `heapdump`만 `none` | 해당 엔드포인트의 접근 수준(`none`, `read-only`, `unrestricted`) |
| `management.endpoints.access.default` | 지정하지 않음(각 엔드포인트 기본값 사용) | 모든 엔드포인트에 적용할 기본 접근 수준. `none`이면 허용 목록 방식이 된다 |
| `management.endpoints.access.max-permitted` | `unrestricted` | 전체 엔드포인트 접근의 상한. `read-only`로 두면 어떤 설정과도 무관하게 쓰기 연산이 막힌다 |
| `management.server.port` | 메인 서버 포트와 동일 | management 전용 포트 |
| `management.server.address` | 모든 인터페이스 | management 서버 바인드 주소. 포트가 메인과 다를 때만 설정 가능 |

여기서 `max-permitted`는 4.x에서 특히 유용합니다. 개별 엔드포인트 설정이나 기본값보다 우선하기 때문에, 사고로 `include: "*"`가 들어가더라도 `read-only`로 상한을 걸어 두면 `shutdown`, `loggers`의 POST, `caches`의 DELETE 같은 쓰기 연산은 동작하지 않습니다. 다만 `env`, `heapdump`, `logfile`처럼 읽기 자체가 민감한 엔드포인트는 `read-only`로도 그대로 열리므로 상한 설정만으로 안전해지지는 않습니다.

> 노출을 넓히는 결정과 접근을 푸는 결정은 보통 다른 사람이 다른 시점에 내립니다. 배포 전 점검에서 두 프로퍼티를 함께 확인해야 하는 이유입니다.

### 1.2 버전별로 바뀐 기본값

Actuator 보안 기본값은 3.0과 3.5에서 크게 바뀌었습니다. 예전 블로그의 "heapdump는 노출만 하면 된다"거나 "민감한 키만 `******`로 가려진다"는 설명은 최신 버전에서 그대로 통하지 않습니다.

| 버전 | 바뀐 내용 | 실무에서 달라지는 점 |
| --- | --- | --- |
| 2.x | `/env`, `/configprops`는 `password`, `secret`, `key`, `token` 같은 민감 키 패턴에 해당하는 값만 `******`로 치환 | 키 이름에 패턴이 없으면 값이 그대로 노출됐다 |
| 3.0 | 키 기반 마스킹 제거. 모든 값이 기본적으로 `******`. `management.endpoint.env.show-values`와 `roles` 도입(`never`, `always`, `when-authorized`). 같은 방식이 `configprops`와 `quartz`에도 적용 | 기존 패턴 마스킹을 기대하고 `show-values=always`를 켜면 사용자 정의 `SanitizingFunction`이 없는 한 값이 원문으로 나온다 |
| 3.4 | `management.endpoint.<id>.access`, `management.endpoints.access.default`, `management.endpoints.access.max-permitted` 도입. `enabled`는 deprecated | `enabled: false` 대신 `access: none`을 쓴다 |
| 3.5 | `heapdump` 엔드포인트 기본값이 `access=none`으로 변경. 사용하려면 노출과 접근을 둘 다 명시해야 한다 | 3.5부터는 `exposure.include=heapdump`만으로는 덤프가 나오지 않는다. 반대로 `access: unrestricted`를 어딘가에 적어 두었다면 그 설정은 지워야 한다 |
| 4.0 | `management.endpoint.<id>.enabled` 제거, `access`로 통일. liveness/readiness 프로브가 기본 활성화되어 `/actuator/health/liveness`, `/actuator/health/readiness` 그룹이 기본으로 생긴다. `EndpointRequest` 패키지가 `org.springframework.boot.security.autoconfigure.actuate.web.*`로 이동 | 3.x용 보안 설정 예제의 import를 그대로 쓰면 컴파일이 깨진다. 3.5 이상에서 `heapdump`가 열려 있다면 누군가 `access: unrestricted`를 넣은 것이다 |
| 4.2.1 | 이 글의 기준 버전. 엔드포인트 접근·노출 기본값은 4.0과 같다 | `include` 기본 `health`, `heapdump`와 `shutdown` 기본 `none` |

`Show` 열거형(3.0 도입)의 동작은 소스에서 확인할 수 있습니다. `never`는 값 자체를 보지 않고 `Sanitizer`가 `SanitizableData.SANITIZED_VALUE`(`******`)로 바꿉니다. `always`는 모든 요청에 원문을, `when-authorized`는 인증된 주체가 있고 지정한 역할이 일치할 때 원문을 보여 줍니다. `show-values`가 `never`가 아니면 `Sanitizer`는 등록된 `SanitizingFunction` 빈들을 차례로 적용하고, 값이 바뀐 첫 함수의 결과를 씁니다. 3.0부터는 이 함수를 기본으로 만들어 주지 않으므로, 직접 등록하지 않았다면 `always`는 말 그대로 원문 노출입니다.

### 1.3 안전한 기본값을 무너뜨리는 세 줄

기본값이 안전해진 것은 사실이지만, 현장에서 사고가 나는 지점은 대부분 다음 세 줄 중 하나입니다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

```yaml
management:
  endpoint:
    env:
      show-values: when-authorized
    heapdump:
      access: unrestricted
```

```java
http.securityMatcher("/api/**");
```

첫째는 모든 엔드포인트를 노출하는 `include: "*"`, 둘째는 값을 열어 주는 `show-values` 변경과 `heapdump` 접근 허용, 셋째는 액추에이터 경로를 어떤 필터 체인에도 걸리지 않게 만드는 좁은 `securityMatcher`입니다. 이 세 가지가 각각 어떻게 동작하는지 2장부터 차례로 살펴봅니다.

---

## 2. heapdump: GET 한 번으로 힙 전체가 내려온다

### 2.1 엔드포인트 구현이 실제로 하는 일

Spring Boot v4.2.1 소스의 `HeapDumpWebEndpoint`는 `@WebEndpoint(id = "heapdump", defaultAccess = Access.NONE)`로 선언되어 있습니다. 3.5 릴리스 노트가 밝힌 기본값 변경이 애노테이션으로 고정된 셈입니다.

`GET /actuator/heapdump` 요청이 들어오면 엔드포인트는 다음 순서로 동작합니다.

1. `ReentrantLock`을 10초까지 기다리며 획득합니다. 다른 덤프가 진행 중이면 10초 뒤 `429 Too Many Requests`를 돌려줍니다.
2. HotSpot JVM이면 `com.sun.management.HotSpotDiagnosticMXBean`의 `dumpHeap(파일경로, live)`를 호출합니다. OpenJ9면 `triggerDumpToFile`을 호출합니다.
3. 임시 디렉터리(`java.io.tmpdir`)에 `heap-yyyy-MM-dd-HH-mm` 접두사와 `.hprof` 확장자로 임시 파일을 만들고, `live` 파라미터가 없으면 HotSpot에서는 `true`를 사용합니다. 쿼리 파라미터로 live 여부를 바꿀 수 있어 `/actuator/heapdump?live=false`처럼 호출할 수도 있습니다.
4. 응답은 파일을 스트리밍하고, 스트림이 닫히면 임시 파일을 삭제합니다. 덤프 파일은 힙을 그대로 담기 때문에 응답 크기가 힙 크기에 준합니다.

HotSpot에서 결과는 HPROF 형식입니다. 스레드 덤프나 메모리 사용량 JSON과 달리, 힙 덤프는 "요약 정보"가 아니라 애플리케이션 메모리의 스냅샷 파일입니다. 여기에 가려 주는 옵션이나 마스킹 계층은 없습니다. `show-values`나 `SanitizingFunction`은 `/env`, `/configprops`, `/quartz`에만 적용되며 힙 덤프와는 무관합니다.

### 2.2 힙 덤프에는 자격 증명이 그대로 들어 있다

전형적인 Spring Boot 서비스의 힙에는 문자열로 다음 값들이 올라가 있습니다.

- **데이터베이스 자격 증명**: `DataSource`, HikariCP 설정 객체, `@ConfigurationProperties` 바인딩 결과의 비밀번호와 JDBC URL
- **토큰 서명 키와 외부 API 키**: JWT 서명 키 바이트, `@ConfigurationProperties`의 비밀 키, S3·결제·메시징 자격 증명
- **인증 컨텍스트와 세션**: Spring Security의 `Authentication`·`SecurityContext`, 세션 저장소에 캐시된 세션 속성, 쿠키와 세션 ID
- **요청·응답 데이터**: 버퍼에 남은 요청 본문, `Authorization` 헤더, 로그인 폼 입력값, 직렬화된 응답
- **개인정보**: 조회된 회원 엔티티, 연락처와 주소 같은 값
- **내부 구조**: 클래스 이름, 라이브러리 버전, 실행한 SQL, 내부 호스트 이름

> 힙 덤프에는 `/env`의 `show-values` 같은 마스킹 스위치가 없습니다. 파일을 내려받은 사람은 메모리에 있던 자격 증명을 그대로 읽을 수 있습니다.

역할 권한이 있는 관리자만 덤프를 내려받더라도 이 파일은 사고 시 가장 먼저 유출되는 자산입니다. 힙 덤프를 분석할 때는 `strings heap.hprof | grep -i "password"` 같은 명령으로 평문 후보를 추려내곤 하는데, 같은 명령이 침입자에게도 똑같이 통한다는 점이 핵심입니다. 그래서 힙 덤프 파일은 티켓, 메신저, 공용 드라이브에 첨부하지 말고, 분석이 끝나면 바로 파기해야 합니다. 힙 덤프 자체를 분석하는 방법은 기존 글 [실전 삽질 7편: OOM의 늪, 힙 덤프와 AI 기반 메모리 누수 패턴 추적](https://find-marshmello.tistory.com/267)을, 컨테이너에서의 힙 덤프 생성은 [K8s 심화: 파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)를 참고하면 됩니다.

`?live=false`도 구분해서 알아 둘 필요가 있습니다. 이 값이면 JVM이 도달 가능한 객체만 남기지 않고, 아직 가비지 컬렉션되지 않고 힙에 남아 있는 도달 불가능 객체까지 함께 덤프합니다. 파일은 더 커지고, 이미 교체한 옛 비밀번호나 만료된 토큰 문자열이 들어 있을 수 있습니다. 반대로 기본값 `true`는 살아 있는 객체만 남기도록 JVM에 요청하므로 파일 크기와 노출 범위가 조금 줄지만, 살아 있는 설정 빈에 들어 있는 현재 비밀번호는 그대로 담깁니다.

### 2.3 진단 기능이 부하 경로가 된다

힙 덤프는 순수한 조회 기능이 아닙니다. HotSpot에서 힙 덤프를 생성하는 동안 애플리케이션 스레드가 세이프포인트에서 멈추고, 임시 파일을 쓰느라 디스크 I/O를 크게 씁니다. 파일 크기는 대략 살아 있는 힙 크기에 준합니다. 엔드포인트가 무인증으로 열려 있으면 공격자는 다음을 할 수 있습니다.

- 정상적인 힙 크기에 준하는 파일을 `/tmp`에 반복 생성해 노드의 디스크를 소진시킵니다. 스트림이 닫히면 파일이 삭제되지만, 다운로드 속도를 늦추면 그 시간 동안 파일이 유지됩니다.
- 요청을 반복해 세이프포인트 정지와 GC·I/O 부하를 유발합니다. 동시에 두 번째 요청은 429로 막히지만, 한 요청이 끝날 때마다 다시 보내면 됩니다.
- 내려받은 덤프에서 2.2절의 자격 증명을 그대로 획득합니다.

결국 heapdump는 "열려 있으면 유출"이면서 "열려 있으면 부하 경로"입니다. 접근 권한이 없으면 404 또는 403이 나와야 하고, 관리자 역할로 제한하더라도 공개 인터넷에서는 도달하지 않게 해야 합니다.

### 2.4 설정 예시

가장 흔한 잘못된 설정은 다음과 같습니다. 모니터링에서 `prometheus`와 `info`를 쓰기 위해 노출 목록을 통째로 열고, 예전 블로그를 따라 heapdump 접근까지 풀어 두는 경우입니다.

```yaml
# 잘못된 예: 3.5 이상에서도 heapdump가 다시 열린다
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    heapdump:
      access: unrestricted
```

4.2.1 기준으로 heapdump를 닫아 두는 최소 설정은 다음 두 줄입니다. 3.5 이상에서는 기본값이 이미 `none`이므로, `access: unrestricted`가 남아 있는지 확인하는 것이 핵심입니다.

```yaml
# heapdump를 명시적으로 닫는다
management:
  endpoint:
    heapdump:
      access: none
```

운영 중 힙이 의심될 때 HTTP 엔드포인트를 여는 대신, 서버에 접속한 운영자가 `jcmd <pid> GC.heap_dump /secure/tmp/heap.hprof`로 로컬에서 덤프를 뜨는 편이 안전합니다. OOM 직전 상태를 남기려면 JVM 옵션 `-XX:+HeapDumpOnOutOfMemoryError`와 `-XX:HeapDumpPath`를 쓰는 방법이 있습니다. 두 방법 모두 HTTP 표면을 넓히지 않습니다.

---

## 3. env와 configprops: 값은 가려도 구조가 새고, 한 줄에 값이 열린다

### 3.1 show-values=never가 가리는 것과 남기는 것

4.2.1 기준 `management.endpoint.env.show-values`의 기본값은 `never`입니다. `EnvironmentEndpointProperties` 소스에서도 `private Show showValues = Show.NEVER;`로 확인됩니다. `Sanitizer.sanitize()`는 `showUnsanitized`가 false이면 값이 null이 아닌 모든 속성을 `******`로 바꿉니다. `configprops`와 `quartz`도 같은 방식입니다.

그런데 `******`가 가리는 것은 값뿐입니다. 응답에는 여전히 속성 이름, 속성이 온 `PropertySource` 이름, 그리고 일부 `origin`이 남습니다. 문서의 응답 구조를 축약한 예시는 다음과 같습니다.

```json
{
  "activeProfiles": ["prod"],
  "defaultProfiles": ["default"],
  "propertySources": [
    {
      "name": "Config resource 'file [/srv/app/config/application-prod.yml]' via location 'file:/srv/app/config/'",
      "properties": {
        "spring.datasource.url": {
          "value": "******",
          "origin": "Config resource 'file [/srv/app/config/application-prod.yml]' via location 'file:/srv/app/config/'"
        },
        "spring.datasource.password": {
          "value": "******",
          "origin": "Config resource 'file [/srv/app/config/application-prod.yml]' via location 'file:/srv/app/config/'"
        },
        "jwt.signing-key": {
          "value": "******",
          "origin": "Config resource 'file [/srv/app/config/application-prod.yml]' via location 'file:/srv/app/config/'"
        }
      }
    },
    {
      "name": "systemEnvironment",
      "properties": {
        "AWS_ACCESS_KEY_ID": { "value": "******" },
        "SPRING_DATASOURCE_PASSWORD": { "value": "******" }
      }
    }
  ]
}
```

이 응답 하나로 공격자는 설정 파일의 절대 경로, 활성 프로파일, 환경 변수 이름 목록, 사용 중인 라이브러리와 플러그인 구성을 알 수 있습니다. `systemProperties`의 `sun.java.command`나 `java.class.path` 같은 키가 보이면 실행 방식과 클래스패스 구조도 드러납니다. `/actuator/env/{toMatch}`처럼 특정 속성 하나만 조회하는 경로도 있습니다. 속성 이름만으로도 다음 공격 단계의 재료가 충분하므로, 값이 가려져 있다는 이유로 env와 configprops 노출을 안전하다고 판단하면 안 됩니다.

### 3.2 when-authorized의 함정: roles를 비우면 인증된 아무 사용자다

`show-values: when-authorized`는 이름만 보면 안전해 보이지만, 조건이 하나 빠져 있으면 사실상 `always`와 같습니다. `Show.isAuthorized()` 소스를 보면 `when-authorized`일 때 주체(principal)가 있으면 일단 통과시키고, `roles` 컬렉션이 비어 있으면 그 자리에서 `true`를 반환합니다. 문서에도 "기본적으로 인증된 모든 사용자가 권한이 있는 것으로 간주된다(by default, any authenticated user is authorized)"라고 적혀 있습니다.

Spring Security가 클래스패스에 있고 커스텀 `SecurityFilterChain`이 없을 때 Boot가 만들어 주는 기본 체인은 `/actuator/health`의 GET만 허용하고 나머지 요청은 "인증만 되면" 통과시킵니다. 즉 일반 고객 계정으로 로그인한 사용자도 같은 애플리케이션의 세션이 있으면 `/actuator/env`의 조건을 만족합니다. 게다가 3.0부터는 민감 키 패턴을 자동으로 마스킹하는 기능이 없어졌으므로, `SanitizingFunction` 빈을 직접 등록하지 않았다면 값이 전부 원문으로 보입니다.

```yaml
# 잘못된 예: roles가 없어 인증된 모든 사용자가 원문 값을 본다
management:
  endpoints:
    web:
      exposure:
        include: "health,info,env,configprops"
  endpoint:
    env:
      show-values: when-authorized
    configprops:
      show-values: when-authorized
```

이 설정이 실제로 의도대로 동작하게 하려면 `management.endpoint.env.roles`와 `management.endpoint.configprops.roles`를 함께 지정해야 합니다. 역할은 `Show.isAuthorized()`에서 `SecurityContext.isUserInRole()`과 Spring Security `Authentication`의 authority 문자열을 직접 비교하는 방식으로 검사됩니다. 따라서 `hasRole("ENDPOINT_ADMIN")`으로 부여하든 `hasAuthority("ENDPOINT_ADMIN")`으로 부여하든, 실제 authority 문자열과 `roles` 값을 정확히 맞춰야 합니다. 가장 안전한 선택은 값을 보여 줄 필요가 없는 한 `show-values`를 건드리지 않고 기본값 `never`로 두는 것입니다.

### 3.3 값을 보여야 한다면 SanitizingFunction을 직접 등록한다

운영 편의상 특정 속성 값을 봐야 한다면, `show-values`를 열기 전에 `SanitizingFunction` 빈부터 등록하는 것이 순서입니다. Spring Boot 3.5 이상에는 조건 필터를 조합하는 헬퍼가 있어서 다음처럼 키 이름이나 값 패턴으로 마스킹 대상을 정할 수 있습니다.

```java
import org.springframework.boot.actuate.endpoint.SanitizingFunction;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class ActuatorSanitizationConfig {

    @Bean
    SanitizingFunction sensitiveValueSanitizer() {
        return SanitizingFunction.sanitizeValue()
                .ifLikelySensitive()
                .ifKeyContains("apikey", "access-key", "session");
    }
}
```

`ifLikelySensitive()`는 키가 `password`, `secret`, `key`, `token`으로 끝나거나 `credentials`를 포함하는 경우, URI 계열 키, `sun.java.command`, `spring.application.json`, VCAP 서비스 키를 민감 후보로 봅니다. 다만 소스 주석이 스스로 밝히듯이 모든 민감 값을 잡아내는 필터는 아니므로, 사내 키 이름이나 토큰 형식을 `ifKeyContains()`, `ifKeyMatches()`, `ifValueStringMatches()`로 추가하고 실제 응답으로 검증해야 합니다. 그리고 `Sanitizer`는 `show-values=never`일 때는 이 함수들을 아예 호출하지 않고 전부 `******`로 바꾸므로, 이 설정은 `show-values`를 `when-authorized`로 올린 뒤 역할 제한과 함께 쓸 때 의미가 있습니다.

### 3.4 읽기만 하는 엔드포인트가 아니다

Actuator에는 읽기 연산만 있는 엔드포인트가 아닙니다. 노출 목록에 넣는 순간 쓰기 경로가 함께 열리는 것들이 있습니다. `management.endpoints.access.max-permitted: read-only`는 이런 쓰기 연산을 전역으로 막는 안전장치입니다.

| 엔드포인트 | 쓰기 요청 | 하는 일 | 열려 있을 때의 위험 |
| --- | --- | --- | --- |
| `loggers` | `POST /actuator/loggers/{name}` | 런타임 로거 레벨 변경 | `TRACE`로 올려 로그 폭증·디스크 소진, 민감 정보 로그 유출 |
| `shutdown` | `POST /actuator/shutdown` | 애플리케이션 종료(기본 접근 `none`) | 서비스 강제 중단 |
| `quartz` | `POST /actuator/quartz/jobs/{group}/{name}` | Quartz 잡 실행(3.5 릴리스 노트에 추가) | 정산·배치 잡 임의 트리거 |
| `caches` | `DELETE /actuator/caches` | 캐시 비우기 | 캐시 스탬피드와 백엔드 부하 |
| `sessions` | `GET`, `DELETE /actuator/sessions/{sessionId}` | 세션 조회·삭제 | 세션 ID 탈취, 강제 로그아웃 |
| `env`(Spring Cloud Commons) | `POST /actuator/env` | 환경 프로퍼티 쓰기와 리바인드 | 아래의 CVE-2026-59284 사례 |
| `gateway`(Spring Cloud Gateway) | `POST /actuator/gateway/routes`, `/refresh` | 라우트 추가와 리프레시 | CVE-2022-22947 원격 코드 실행으로 이어짐 |

Spring Cloud Commons의 `application-context-services` 문서는 Actuator 애플리케이션에 `POST /actuator/env`(활성화하려면 `management.endpoint.env.post.enabled=true`와 `management.endpoint.env.post.valid-keys-regex`), `/actuator/refresh`, `/actuator/restart`, `/actuator/pause`, `/actuator/resume` 같은 추가 엔드포인트가 생긴다고 설명합니다. 2026년 공개된 CVE-2026-59284는 이 쓰기 가능한 `/actuator/env`가 허용 목록 없이 임의의 키를 환경에 쓸 수 있었던 문제입니다. 이후 버전은 `valid-keys-regex`에 맞는 키만 받고, 이 값이 비어 있으면 쓰기 자체를 거부합니다.

2022년 공개된 CVE-2022-22947는 Spring Cloud Gateway의 Gateway Actuator 엔드포인트가 활성화·노출·무인증 상태일 때 SpEL 표현식 주입으로 원격 코드 실행이 가능했던 문제입니다. NVD는 CVSS 3.1 10.0으로 평가했고 CISA의 알려진 악용 취약점 목록에도 올랐습니다. Spring의 권고는 엔드포인트가 필요 없으면 비활성화(3.x 기준 `management.endpoint.gateway.enabled: false`)하고, 필요하면 Spring Security로 보호하라는 것입니다. 이 두 사례가 보여 주는 공통점은, 실무에서 액추에이터를 "내부용"으로 열었는데 실제로는 인증 없이 도달 가능했다는 점입니다.

---

## 4. 노출이 실제로 열리는 세 가지 경로

### 4.1 `include: "*"` 습관

모니터링 구성을 하다 보면 Prometheus 스크레이프를 위해 `prometheus`를, 대시보드를 위해 `info`를 열고, 나머지도 나중에 필요할 것 같아 `include: "*"`로 두는 경우가 있습니다. 이때 `/actuator`의 discovery 페이지는 노출된 모든 엔드포인트 링크를 나열합니다. 공격자는 링크 목록만 보고 `/actuator/env`, `/actuator/mappings`, `/actuator/logfile` 같은 경로를 바로 추측할 수 있습니다.

`include`는 명시 목록으로 두고, 새 엔드포인트가 의존성으로 추가됐을 때 자동으로 열리지 않게 해야 합니다.

```yaml
# 잘못된 예
management:
  endpoints:
    web:
      exposure:
        include: "*"

# 권장 예
management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
```

`exclude`는 `include`보다 우선하지만, `include: "*"`와 `exclude` 조합은 의존성을 추가할 때마다 제외 목록을 손봐야 하는 구조라서 오래 버티기 어렵습니다. discovery 페이지조차 링크를 남기기 싫다면 `management.endpoints.web.discovery.enabled=false`로 끌 수 있지만, 이는 정보를 줄이는 보조 수단일 뿐입니다.

### 4.2 커스텀 SecurityFilterChain과 자동 설정 back-off

Spring Security가 클래스패스에 있고 사용자가 정의한 `SecurityFilterChain` 빈이 없을 때, Boot의 `ManagementWebSecurityAutoConfiguration`은 `health` 엔드포인트의 GET 요청과 추가 헬스 경로만 `permitAll`로 열고, 나머지 모든 요청에 `authenticated()`를 요구하는 체인을 하나 만듭니다. 여기에 `formLogin()`과 `httpBasic()`이 붙습니다. 이 자동 설정은 `@ConditionalOnDefaultServletWebSecurity` 조건을 달고 있어서, 사용자가 `SecurityFilterChain` 빈을 하나라도 정의하면 통째로 물러납니다.

이 구조에서 현장에 자주 생기는 문제는 세 가지입니다.

1. **기본 체인은 "인증만" 요구합니다.** 노출된 `env`나 `logfile`에 대해 관리자 역할을 확인하지 않습니다. 일반 사용자 계정 세션으로도 접근할 수 있습니다.
2. **커스텀 체인이 자동 설정을 끕니다.** 아래처럼 `/api/**`만 매칭하는 체인을 하나 정의하면 자동 설정이 물러나고, `/actuator/**` 요청은 어느 체인에도 걸리지 않아 필터 없이 통과합니다. 노출 목록에만 있다면 인증 없이 응답합니다.
3. **별도 management 포트에서 체인 순서가 꼬입니다.** `EndpointRequest`는 포트가 아니라 엔드포인트 경로를 매칭합니다. management 포트로 들어온 요청 중 엔드포인트가 아닌 경로는 다음 체인으로 넘어갑니다. 이 동작은 Spring Boot 이슈 #50355에서 "설계상 의도"로 확인되었고, 액추에이터 체인을 가장 앞에 두어야 한다는 점이 강조됐습니다.

> `SecurityFilterChain` 빈을 하나라도 직접 정의하면 Boot의 액추에이터 보안 자동 설정은 통째로 물러납니다. 액추에이터 경로를 다루는 체인을 직접 만들지 않으면, 노출된 엔드포인트는 그 순간 보호를 잃습니다.

```java
// 잘못된 예: 액추에이터 경로가 어떤 체인에도 걸리지 않는다
@Bean
SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
    http.securityMatcher("/api/**");
    http.authorizeHttpRequests((requests) -> requests.anyRequest().authenticated());
    return http.build();
}
```

올바른 구성은 액추에이터 전용 체인을 `@Order(1)`로 가장 앞에 두고, 헬스만 열고 나머지는 관리자 역할을 요구한 뒤, 애플리케이션용 체인을 `@Order(2)`로 두는 것입니다. 다음은 4.2.1 기준 예시입니다. 3.x에서는 `EndpointRequest`의 패키지가 `org.springframework.boot.actuate.autoconfigure.security.servlet`이었으므로 import만 바꾸면 같은 구조가 됩니다.

```java
import org.springframework.boot.security.autoconfigure.actuate.web.servlet.EndpointRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

import static org.springframework.security.config.Customizer.withDefaults;

@Configuration(proxyBeanMethods = false)
public class ActuatorSecurityConfig {

    @Bean
    @Order(1)
    SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
        http.securityMatcher(EndpointRequest.toAnyEndpoint());
        http.authorizeHttpRequests((requests) -> requests
                .requestMatchers(EndpointRequest.to("health"))
                .hasAuthority("ENDPOINT_ADMIN");
        http.httpBasic(withDefaults());
        return http.build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain applicationChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests((requests) -> requests
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated());
        http.formLogin(withDefaults());
        return http.build();
    }
}
```

첫 번째 체인에서 헬스까지 닫아 두고 싶다면 `.requestMatchers(EndpointRequest.to("health")).permitAll()`을 빼고 전부 `hasAuthority("ENDPOINT_ADMIN")`으로 두면 됩니다. `EndpointRequest.to("heapdump")`처럼 ID로 지정한 매처는 해당 엔드포인트의 하위 경로 전체(`/actuator/heapdump/**`)를 매칭합니다. `EndpointRequest.toAnyEndpoint()`는 discovery 페이지인 기본 경로까지 포함하며, `.excluding(ShutdownEndpoint.class)`처럼 특정 엔드포인트를 제외할 수 있습니다.

CSRF도 함께 기억해야 합니다. Spring Security 기본값에서는 CSRF 보호가 켜져 있어서 `POST`를 쓰는 `loggers`, `shutdown` 등은 CSRF 토큰 없이 호출하면 403이 됩니다. 모니터링용 API라고 해서 CSRF를 전체 비활성화하면 그만큼 보호가 약해지므로, 액추에이터 체인에만 필요한 만큼만 조정하는 편이 낫습니다.

### 4.3 management.server.port, Nginx, Kubernetes

management 엔드포인트를 메인 포트와 다른 포트로 분리하면, 공개 Ingress나 로드밸런서가 메인 포트만 바라보도록 구성할 수 있습니다.

```yaml
management:
  server:
    port: 8081
```

여기에 주의할 점이 있습니다. 문서에 따르면 `management.server.address`는 management 포트가 메인 서버 포트와 다를 때만 설정할 수 있고, `127.0.0.1`로 두면 로컬 접속만 허용됩니다. 가상 머신이나 베어메탈에서는 이 조합이 편하지만, Kubernetes에서는 kubelet의 HTTP 프로브가 파드 IP로 접속하므로 `127.0.0.1`에 바인드하면 프로브가 실패합니다. 컨테이너에서는 바인드 주소를 기본값(`0.0.0.0`)으로 두고, Service와 NetworkPolicy로 접근을 통제하는 편이 일반적입니다.

Nginx가 같은 컨테이너나 호스트에서 프록시하는 구성이라면 공개 가상 호스트에서 액추에이터 경로를 먼저 잘라냅니다.

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    # discovery 페이지(/actuator)와 하위 경로를 외부에 내보내지 않는다
    location = /actuator {
        return 404;
    }
    location ^~ /actuator/ {
        return 404;
    }

    location / {
        proxy_pass http://order_api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

사내 모니터링 대역에서만 허용해야 한다면 `return 404;` 대신 `allow 10.20.0.0/16;`과 `deny all;`을 두고 프록시를 붙입니다. 403 대신 404를 주는 이유는 경로의 존재 자체를 드러내지 않기 위해서입니다. `location ^~`는 정규식 `location`보다 우선하므로 `/actuator`를 다른 정규식 규칙이 가로채지 못하게 막습니다. `management.endpoints.web.base-path`를 `/manage`로 바꾸거나 `path-mapping`으로 경로를 바꾸는 것은 이름을 덜 알려지게 할 뿐 보안 경계가 아니므로, 프록시 규칙과 인증 설정을 함께 고쳐야 합니다.

Kubernetes에서는 Service가 메인 포트만 노출하도록 하고, management 포트는 Service에 넣지 않습니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-api
  namespace: shop
spec:
  selector:
    app: order-api
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

NetworkPolicy로도 한 겹 더 막을 수 있습니다. 아래 정책은 `order-api` 파드로 들어오는 트래픽을 Ingress 컨트롤러 네임스페이스의 8080 포트와 모니터링 네임스페이스의 8081 포트로 제한하는 예시입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-api-ingress
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: order-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - protocol: TCP
          port: 8081
```

NetworkPolicy는 허용 규칙을 추가하는 방식이라, 목록에 없는 출처는 모두 막힙니다. 다만 kubelet의 HTTP 프로브 트래픽이 어떤 출처 주소로 보이는지는 CNI 구현에 따라 다르므로, 프로브가 8081을 향한다면 노드 CIDR에서 오는 트래픽을 허용하거나 exec 프로브로 바꿔야 할 수 있습니다. 정책을 적용한 뒤에는 실제로 프로브가 실패하지 않는지, 파드가 Ready 상태를 유지하는지 반드시 확인해야 합니다. 이 주제는 [K8s 심화: Graceful Shutdown과 preStop 훅](https://find-marshmello.tistory.com/306)처럼 배포 중 상태 전이를 다루는 글과도 연결됩니다.

---

## 5. 점검 절차와 기준 설정

### 5.1 공개 주소에서 discovery 페이지부터 확인한다

점검은 `/actuator` discovery 페이지부터 여는 것이 가장 빠릅니다. 노출된 엔드포인트 목록이 `_links`로 나오기 때문에, heapdump처럼 무거운 요청을 보내지 않고도 노출 여부를 알 수 있습니다.

```bash
BASE=https://api.example.com

# 1) discovery 페이지: 200이면 노출된 엔드포인트 링크가 그대로 보인다
curl -s -o /dev/null -w "%{http_code} /actuator\n" "$BASE/actuator"

# 2) 링크가 보이면 응답 본문에서 heapdump, env, logfile 같은 키를 확인한다
curl -s "$BASE/actuator" | head -c 2000

# 3) 개별 경로의 상태 코드를 확인한다
curl -s -o /dev/null -w "%{http_code} /actuator/env\n" "$BASE/actuator/env"
curl -s -o /dev/null -w "%{http_code} /actuator/logfile\n" "$BASE/actuator/logfile"
curl -s -o /dev/null -w "%{http_code} /actuator/threaddump\n" "$BASE/actuator/threaddump"
```

`/actuator/heapdump`는 확인 삼아 GET을 보내면 서버가 실제로 힙 덤프를 생성합니다. 외부 서비스에서는 discovery 페이지의 링크 유무와 `401`, `403`, `404` 응답으로 판단하고, 본인 서비스에서 굳이 확인해야 한다면 `--max-time`을 짧게 주고 테스트 환경에서만 실행하는 편이 안전합니다. 응답 코드의 의미는 다음과 같습니다.

| 응답 | 의미 | 판단 |
| --- | --- | --- |
| `401`, `403` | 인증 또는 권한이 막고 있음 | 보호되고 있음. 다만 어떤 역할이 필요한지 확인 |
| `404` | 노출되지 않았거나 접근이 `none`으로 제거됨 | 좋은 상태 |
| `200` | 누구나 읽을 수 있음 | 엔드포인트별로 아래 기준으로 판단 |
| `405` | GET이 허용되지 않는 경로 | 쓰기 전용 경로일 수 있으므로 해당 메서드까지 별도 확인 |

4.2.1 기본값과 함께 정리하면 점검 우선순위는 다음 표와 같습니다.

| 엔드포인트 | 기본 access(4.2.1) | 공개 주소에서 기대하는 응답 | 200일 때의 심각도 |
| --- | --- | --- | --- |
| `health` | `unrestricted` | 200 | 허용. 단 `show-details`, `show-components`가 `never`인지 확인 |
| `info` | `unrestricted` | 401, 403, 404 | 빌드·git 정보 노출. 낮음 |
| `env`, `configprops` | `unrestricted` | 401, 403, 404 | 높음. 속성 이름·경로·프로파일 노출, `show-values`에 따라 값 유출 |
| `heapdump` | `none` | 절대 200이면 안 됨 | 치명적. 자격 증명과 개인정보 전체 노출 |
| `logfile` | `unrestricted` | 401, 403, 404 | 치명적. 로그에 토큰·개인정보가 섞일 수 있음 |
| `threaddump`, `mappings`, `beans`, `conditions` | `unrestricted` | 401, 403, 404 | 중간. 내부 구조 노출 |
| `metrics`, `prometheus` | `unrestricted` | 401, 403, 404 또는 모니터링 대역만 | 중간. 트래픽·내부 경로 노출 |
| `loggers`, `caches`, `sessions`, `quartz` | `unrestricted` | 401, 403, 404 | 높음. 쓰기·삭제 연산 포함 |
| `shutdown` | `none` | 404 | 200이면 서비스 종료 위험 |
| `gateway`, `refresh`, `restart`, `pause`, `resume` | Spring Cloud가 추가 | 401, 403, 404 | 매우 높음. CVE-2022-22947, CVE-2026-59284 사례 |

### 5.2 기준 설정 예시

다음은 4.2.1 기준의 기준 설정입니다. 허용 목록 방식으로 두고, health·info·prometheus만 읽기 전용으로 남기며, 나머지는 컨텍스트에서 제거합니다.

```yaml
management:
  server:
    port: 8081
  endpoints:
    access:
      default: none
      max-permitted: read-only
    web:
      exposure:
        include: "health,info,prometheus"
  endpoint:
    health:
      access: read-only
      show-details: never
      show-components: never
      probes:
        enabled: true
    info:
      access: read-only
    prometheus:
      access: read-only
    env:
      access: none
    configprops:
      access: none
    heapdump:
      access: none
    shutdown:
      access: none
```

`management.endpoints.access.default: none`을 설정하면 개별 `access`가 `none`이 아닌 엔드포인트만 애플리케이션 컨텍스트에 남습니다. `max-permitted: read-only`는 어떤 설정이 추가되어도 쓰기 연산을 허용하지 않는 상한입니다. health의 `show-details`와 `show-components`는 기본값이 `never`이지만, 다른 문서에서 복사한 설정이 남는 경우가 많아 명시하는 편이 좋습니다. 4.0부터 liveness/readiness 프로브가 기본 활성화되므로 Kubernetes 환경이라면 `probes.enabled: true`를 유지합니다. info는 기본적으로 `build`와 `git` 정보만 노출하고 `env`, `java`, `os`, `process`는 꺼져 있으므로, `management.info.*`로 의도치 않게 켠 항목이 없는지 점검합니다.

### 5.3 배포 전 체크리스트

| 확인 항목 | 기준 | 확인 방법 |
| --- | --- | --- |
| 노출 목록 | `include: "*"`가 없고 필요한 ID만 명시 | 설정 파일 검색, `/actuator` discovery 응답 확인 |
| heapdump와 shutdown | 3.5 이상에서도 `access: none` 명시 | `management.endpoint.*.access` 검색 |
| env와 configprops | `show-values`가 없거나 `never`. 값을 봐야 하면 역할 제한과 `SanitizingFunction` 동반 | 설정 검색, 빈 등록 여부 확인 |
| health 상세 | `show-details`, `show-components`가 `never` | 설정 검색, `/actuator/health` 응답 확인 |
| 커스텀 SecurityFilterChain | 액추에이터 전용 체인이 `@Order(1)`로 앞에 있고 관리자 authority를 요구 | 코드 리뷰, 인증 없이 `/actuator/env` 호출해 401, 403 확인 |
| management 포트 | Service, Ingress, 로드밸런서 규칙에 없음 | 매니페스트 검색, 외부에서 8081 접속 시도 |
| 앞단 차단 | Nginx 또는 NetworkPolicy가 공개 경로를 404로 막음 | 외부 주소에서 경로별 상태 코드 확인 |
| 의존성 | Spring Cloud Gateway, Spring Cloud Commons가 최신 패치 | 버전 확인, CVE-2022-22947과 CVE-2026-59284 대조 |
| 의존성 포함 여부 | 모듈에 `spring-boot-starter-actuator`가 의도치 않게 들어오지 않음 | 의존성 트리 확인 |
| 산출물 관리 | 힙 덤프와 로그 파일을 외부 공유 채널에 첨부하지 않음 | 분석 완료 후 파기 절차 확인 |

---

## 6. 자주 나오는 오해

| 오해 | 실제 |
| --- | --- |
| "내부망이니까 괜찮다" | 같은 클러스터의 모든 파드, SSRF를 허용하는 다른 서비스, VPN에 연결된 단말에서 접근할 수 있습니다. heapdump는 인증 없는 GET 한 번으로 끝납니다 |
| "경로를 `/manage`로 바꿨다" | `base-path`와 `path-mapping`은 탐색 비용만 높입니다. discovery 페이지와 응답 헤더, 로그로 경로가 드러납니다 |
| "health만 열었으니 안전하다" | `show-details=always`면 DB 종류, 디스크 경로 같은 컴포넌트 정보가 노출됩니다. 4.0부터는 liveness/readiness 그룹이 기본으로 생깁니다 |
| "Spring Security가 있으면 보호된다" | 커스텀 `SecurityFilterChain`이 하나라도 있으면 자동 설정이 통째로 물러나고, 기본 자동 설정도 "인증된 아무 사용자"만 요구합니다 |
| "env는 값이 `******`라 안전하다" | 속성 이름, 설정 파일 경로, 프로파일, 환경 변수 이름은 그대로 보입니다. `show-values` 한 줄이면 값이 열리고, heapdump에는 마스킹 자체가 없습니다 |
| "heapdump는 진단용이니 열어 둔다" | 덤프는 메모리 전체의 스냅샷이고, 생성 중 스레드 정지와 디스크 I/O 부하를 만듭니다. 필요할 때만 관리자 역할과 내부망으로 제한합니다 |

---

## 7. 정리

Spring Boot 4.2.1의 기본값은 3.0과 3.5를 거치며 꽤 안전해졌습니다. 노출은 `health`만, `env`와 `configprops` 값은 `******`, `heapdump`와 `shutdown`은 접근 자체가 `none`입니다. 그런데도 사고가 나는 이유는 기본값이 아니라 그 위에 얹는 설정에 있습니다. 모니터링을 위해 `include: "*"`를 넣고, 값을 보려고 `show-values: when-authorized`를 쓰면서 역할을 비워 두고, `/api/**`만 매칭하는 커스텀 체인을 하나 추가하는 순간 기본값의 보호는 사라집니다.

점검은 세 가지 질문으로 좁힐 수 있습니다. 첫째, 공개 주소에서 `/actuator`와 `/actuator/env`, `/actuator/heapdump`가 401, 403, 404 중 무엇을 돌려주는가. 둘째, 액추에이터 경로가 어느 `SecurityFilterChain`에 걸리고 그 체인이 어떤 역할을 요구하는가. 셋째, management 포트가 Service, Ingress, Nginx, NetworkPolicy 중 어디에서도 공개 통로와 연결되어 있지 않은가. 이 세 질문에 답이 나오면 heapdump와 env가 자격 증명을 흘리는 경로는 대부분 닫힙니다.

> 핵심은 "값을 가렸는가"가 아니라 "누가 그 값이 들어 있는 응답에 도달할 수 있는가"입니다. heapdump에는 가릴 수단이 아예 없고, env는 한 줄로 값이 열리며, 커스텀 보안 체인 하나가 자동 설정을 끄는 순간 모든 것이 인증 없이 열립니다.

---

## 참고 문서

- [Spring Boot 4.2.1 Reference, Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot 4.2.1 Reference, Monitoring and Management Over HTTP](https://docs.spring.io/spring-boot/reference/actuator/monitoring.html)
- [Spring Boot 4.2.1 How-to, Actuator](https://docs.spring.io/spring-boot/how-to/actuator.html)
- [Spring Boot 4.2.1 Actuator REST API](https://docs.spring.io/spring-boot/api/rest/actuator/index.html)
- [Actuator REST API, Heap Dump (heapdump)](https://docs.spring.io/spring-boot/api/rest/actuator/heapdump.html)
- [Actuator REST API, Environment (env)](https://docs.spring.io/spring-boot/api/rest/actuator/env.html)
- [Actuator REST API, Log File (logfile)](https://docs.spring.io/spring-boot/api/rest/actuator/logfile.html)
- [Spring Boot 3.0 Migration Guide, Actuator Endpoints Sanitization](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes)
- [Spring Boot 3.5 Release Notes, Actuator heapdump Endpoint](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.5-Release-Notes)
- [Spring Boot 4.0 Migration Guide, Upgrading Actuator and Production-Ready Features](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Boot v4.2.1 소스, HeapDumpWebEndpoint](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/management/HeapDumpWebEndpoint.java)
- [Spring Boot v4.2.1 소스, EnvironmentEndpoint](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/env/EnvironmentEndpoint.java)
- [Spring Boot v4.2.1 소스, Sanitizer](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/endpoint/Sanitizer.java)
- [Spring Boot v4.2.1 소스, Show](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/endpoint/Show.java)
- [Spring Boot v4.2.1 소스, SanitizingFunction](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator/src/main/java/org/springframework/boot/actuate/endpoint/SanitizingFunction.java)
- [Spring Boot v4.2.1 소스, PropertiesEndpointAccessResolver](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-actuator-autoconfigure/src/main/java/org/springframework/boot/actuate/autoconfigure/endpoint/PropertiesEndpointAccessResolver.java)
- [Spring Boot v4.2.1 소스, ManagementWebSecurityAutoConfiguration](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/actuate/web/servlet/ManagementWebSecurityAutoConfiguration.java)
- [Spring Boot v4.2.1 소스, EndpointRequest](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security/src/main/java/org/springframework/boot/security/autoconfigure/actuate/web/servlet/EndpointRequest.java)
- [EndpointRequest API 문서](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/security/autoconfigure/actuate/web/servlet/EndpointRequest.html)
- [Spring Boot 이슈 #50355, 별도 management 포트에서의 필터 체인 적용](https://github.com/spring-projects/spring-boot/issues/50355)
- [Spring Cloud Commons, Application Context Services(Endpoints)](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/application-context-services.html)
- [Spring 보안 권고, CVE-2022-22947](https://spring.io/security/cve-2022-22947)
- [NVD, CVE-2022-22947](https://nvd.nist.gov/vuln/detail/CVE-2022-22947)
- [CVE-2026-59284, Spring Cloud Commons 쓰기 가능 env 엔드포인트](https://www.herodevs.com/vulnerability-directory/cve-2026-59284)
- [OWASP Top 10 2021, A05 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)
- [OWASP API Security Top 10 2023, API8 Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/)
- [티스토리, 실전 삽질 7편 OOM과 힙 덤프](https://find-marshmello.tistory.com/267)
- [티스토리, 보안 심화 HTTP 요청 밀수](https://find-marshmello.tistory.com/303)
- [티스토리, Java 트러블슈팅 OutOfMemoryError: Metaspace](https://find-marshmello.tistory.com/311)
- [티스토리, K8s 심화 파드 OOMKilled와 CrashLoopBackOff](https://find-marshmello.tistory.com/313)
