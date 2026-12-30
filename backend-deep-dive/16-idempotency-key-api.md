# [백엔드 심화] 멱등성 키(Idempotency-Key) API — 결제 재시도가 두 번 처리되지 않게 하는 설계

결제 버튼을 두 번 누르거나 모바일 SDK가 타임아웃 뒤 요청을 다시 보내면, 서버에는 같은 결제 요청이 두 번 도착합니다. 타임아웃은 실패가 아니라 '결과를 모름'이라는 뜻이어서, 클라이언트는 기다릴 수도 포기할 수도 없습니다. 서버가 "이 요청은 아까 그 요청의 재시도"라고 알아볼 수 있어야 비로소 재시도가 안전해집니다.

본 아티클에서는 Idempotency-Key 헤더의 계약(키, 요청 지문, 상태 코드, 보관 기간), Redis와 DB로 처리 중 중복을 막는 방법, 결제 게이트웨이까지 같은 키를 전달하는 설계를 분석합니다.

IETF HTTPAPI 워킹그룹의 `Idempotency-Key` 헤더 초안(draft-ietf-httpapi-idempotency-key-header-09)과 Stripe·PayPal의 공개 문서를 기준으로 정리했습니다. 코드 예제는 Java 21, Spring Boot, MySQL 8(InnoDB), Redis 구문을 기준으로 한 개념 구현이며, 성능 수치는 직접 측정하지 않았습니다. `CachedBodyRequest`, `rowMapper`처럼 흐름과 무관한 코드는 본문을 생략했습니다.

---

## 1. 타임아웃은 실패가 아니라 '결과를 모름'이다

### 1.1 재시도가 생기는 네 가지 경로

결제 API를 호출하는 쪽을 보면, 재시도는 클라이언트 개발자가 고의로 넣지 않아도 생깁니다.

- **사용자의 중복 입력**: 응답이 늦어 사용자가 결제 버튼을 다시 누릅니다. 앱이 버튼을 비활성화하지 않았다면 같은 주문으로 요청이 두 번 나갑니다.
- **SDK와 프록시의 자동 재시도**: 모바일 HTTP 라이브러리, 서비스 메시지, 로드 밸런서, API 게이트웨이가 연결 오류나 502·503 응답을 받고 POST를 다시 보내는 설정을 가진 경우가 있습니다.
- **타임아웃 후 사용자 재시도**: 서버는 결제를 끝냈는데 응답이 네트워크에서 끊겼습니다. 사용자는 "결제가 안 됐다"고 생각하고 같은 주문을 다시 결제합니다.
- **비동기 메시지의 재전달**: Outbox 릴레이, Kafka Consumer, 웹훅 수신기 모두 '적어도 한 번(at-least-once)' 전달을 전제로 하므로 같은 메시지가 다시 옵니다.

이 네 경로의 공통점은 클라이언트가 첫 요청의 결과를 모른다는 것입니다. 첫 요청이 실패했다고 확신할 수 없으니 재시도를 막을 수도, 그냥 보내게 둘 수도 없습니다.

### 1.2 HTTP의 멱등성과 POST 결제

RFC 9110에서 `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`는 같은 요청을 여러 번 보내도 서버 효과가 한 번과 같은 멱등한 메서드입니다. 반면 `POST`와 `PATCH`는 멱등하지 않습니다. "결제를 생성한다"는 요청은 대표적인 `POST`이고, 서버는 두 요청이 같은 의도의 재시도인지 서로 다른 두 번의 결제인지 구분할 방법이 없습니다.

구분할 정보를 요청에 실어 보내는 것이 `Idempotency-Key` 헤더입니다. 클라이언트가 요청마다 키를 만들고, 서버는 같은 키로 들어온 두 번째 요청을 첫 요청의 재시도로 취급합니다. IETF 초안은 이 헤더를 Structured Header의 문자열 값으로 정의하고, UUID(RFC 9562)나 비슷한 무작위 값을 권장합니다. Stripe은 실제로 `Idempotency-Key` 헤더를 쓰고 최대 길이를 255자로 두며, V4 UUID처럼 충분한 엔트로피가 있는 값을 권합니다. PayPal은 같은 개념을 `PayPal-Request-Id` 헤더로 제공합니다.

키는 비밀번호가 아니라 요청의 이름표입니다. 이메일 주소나 주민번호처럼 민감한 값을 키에 넣지 말아야 하고, 로그에 남길 때도 키 자체가 아니라 앞부분만 남기는 편이 좋습니다.

---

## 2. Idempotency-Key의 계약

헤더 이름만 정하면 구현이 끝나는 것이 아닙니다. 같은 키가 다시 왔을 때 서버가 무엇을 돌려줄지, 다른 본문에 같은 키가 왔을 때 어떻게 할지, 키를 얼마나 보관할지까지 정해야 합니다.

### 2.1 키의 유효 범위는 계정과 엔드포인트다

IETF 초안은 키가 유일해야 하며 다른 요청 본문에 재사용되어서는 안 된다고 규정합니다. 동시에 보안 고려사항에서 계정 식별자를 포함한 복합 키(composite key)로 조회할 것을 권합니다. 키가 짧거나 예측 가능하면 다른 고객의 키를 맞혀 그 응답을 읽어낼 수 있고, 키를 검증 없이 조회 조건에 넣으면 인젝션의 통로가 되기 때문입니다.

실무에서는 `(owner_id, operation, idempotency_key)` 세 값의 조합을 유일 키로 둡니다. 같은 UUID라도 계정이 다르면 다른 요청이고, 같은 계정이라도 "결제 생성"과 "환불 생성"은 다른 엔드포인트이므로 서로의 키를 침범하지 않게 합니다. 키는 길이(예: 255자)와 허용 문자(ASCII 출력 가능 문자)를 검증하고, 어긋나면 처리 전에 400으로 거절합니다.

### 2.2 같은 키, 다른 본문은 거부한다: 요청 지문

키만 보고 응답을 재생하면 위험한 경우가 있습니다. 클라이언트 버그로 같은 키에 금액을 바꿔 보내면, 서버는 첫 결제의 "성공" 응답을 그대로 돌려주고 사용자는 2만 원이 결제된 줄 알지만 실제로는 다른 요청이었습니다. 그래서 서버는 키와 함께 **요청 지문(fingerprint)** 을 저장하고, 두 번째 요청의 지문이 다르면 첫 응답을 돌려주지 않고 거절합니다.

지문은 보통 메서드, 경로, 요청 본문을 정규화한 뒤 해시(SHA-256 등)한 값입니다. 계산에서 주의할 점이 있습니다.

- **원문 바이트를 그대로 해시하면** 같은 요청이라도 JSON 필드 순서나 공백이 달라지면 다른 지문이 됩니다. 서버가 역직렬화한 DTO를 키 정렬된 형태로 다시 직렬화해 해시하는 편이 안정적입니다.
- **재시도마다 바뀌는 필드는 제외합니다.** 클라이언트가 만든 타임스탬프, 요청 서명, 추적 ID는 두 번째 요청에서 달라질 수 있으므로 지문 대상에서 빼거나, 서명 검증 후의 본문만 지문에 넣습니다.
- **지문은 일부 필드만 덮을 수도 있습니다.** 초안도 선택 필드만 해시하는 방식을 허용하지만, 그러면 그 밖의 필드가 달라진 재사용을 탐지하지 못합니다. 결제 금액과 통화, 주문 번호처럼 결과를 바꾸는 필드는 반드시 포함합니다.

지문이 다르면 IETF 초안은 422(Unprocessable Content)를, Stripe은 원본과 파라미터가 다를 때 오류를 반환하도록 문서화하고 있습니다.

### 2.3 응답까지 저장해서 '재생'한다

재시도에 대한 응답은 새로 계산한 결과가 아니라 첫 요청의 결과를 그대로 돌려주는 **재생(replay)** 입니다. 그래야 클라이언트 입장에서 몇 번을 보내도 같은 응답을 받고, 진행 상태를 동일하게 해석할 수 있습니다. 저장할 내용은 다음과 같습니다.

- HTTP 상태 코드(201과 200을 구분해야 합니다)
- 응답 본문(JSON)
- `Content-Type`, `Location`처럼 클라이언트가 다시 쓸 수 있는 응답 헤더
- 처리 시각과 만료 시각

응답 본문이 아주 크거나 파일처럼 바이너리라면 본문 전체 대신 리소스 ID와 조회 URL만 저장하고, 재시도 시 그 포인터로 응답을 다시 만들게 합니다. 저장 크기에 상한(예: 64KB)을 두지 않으면 결제 한 건에 수 MB짜리 응답이 저장되면서 저장소가 먼저 버티지 못합니다.

### 2.4 상태 코드로 정리하는 중복 시나리오

| 상황 | 서버 판단 | 권장 응답(IETF 초안 기준) | 클라이언트 동작 |
|---|---|---|---|
| 헤더 없음 | 필수 헤더 누락 | 400 Bad Request | 헤더를 붙여 다시 보냄 |
| 처음 보는 키 | 신규 요청 | 정상 처리 후 원래 상태 코드 | 응답 확인 |
| 같은 키, 같은 지문, 완료됨 | 재시도 | 저장한 상태 코드와 본문 재생 | 첫 응답과 동일하게 처리 |
| 같은 키, 같은 지문, 처리 중 | 동시 재시도 | 409 Conflict | 잠시 후 같은 키로 다시 조회·재시도 |
| 같은 키, 다른 지문 | 잘못된 키 재사용 | 422 Unprocessable Content | 키를 새로 만들어 요청을 고침 |
| 만료된 키 | 처음 보는 키와 동일 | 새 요청으로 처리 | 별도 방어 필요(5.4절) |

핵심은 **처리 중**과 **완료**를 구분하는 것입니다. 처리 중인 요청이 아직 끝나지 않았는데 그럴듯한 응답을 만들어 주면 안 되고, 그렇다고 두 번째 요청이 결제를 다시 실행하게 두어서도 안 됩니다. 그래서 상태를 `PROCESSING`과 `COMPLETED`로 나눠 저장합니다.

---

## 3. 저장소 설계: Redis, DB, 그리고 하이브리드

키와 응답을 어디에 둘지가 구현의 절반입니다. Redis는 빠르고 TTL이 내장되어 있지만 복제 지연이 있고, DB는 느리지만 커밋된 데이터에 대해 강한 일관성을 보장합니다. 결제처럼 사고가 나면 돈이 나가는 경로에서는 둘의 역할을 나누는 편이 안전합니다.

### 3.1 Redis SET NX PX로 선점하기

Redis에서 "이 키를 처음 잡는 요청만 성공시킨다"는 동작은 `SET key value NX PX milliseconds` 한 명령으로 원자적으로 처리됩니다. `SETNX`와 `EXPIRE`를 두 번 호출하면 그 사이 프로세스가 죽었을 때 만료 없는 키가 남는 경쟁 조건이 생기므로, 반드시 `SET ... NX PX` 또는 `SET ... NX EX` 조합을 한 번에 보내야 합니다. Redis 공식 문서도 분산 락에서 이 조합을 먼저 소개합니다.

```java
String redisKey = "idem:" + ownerId + ":" + operation + ":" + key;

// 처음 선점한 요청만 true. TTL은 처리 중 임대 기간이다.
Boolean claimed = redis.opsForValue()
        .setIfAbsent(redisKey, "PROCESSING:" + requestHash, Duration.ofSeconds(30));

if (!Boolean.TRUE.equals(claimed)) {
    return handleExisting(redisKey, requestHash);   // 409, 422, 또는 저장된 응답 재생
}

// 처리가 끝나면 같은 키를 완료 응답으로 덮어쓰고 보관 기간으로 TTL을 늘린다.
redis.opsForValue().set(redisKey, completedJson, Duration.ofHours(24));
```

여기서 TTL을 두 단계로 나눈 이유가 있습니다. 처음부터 24시간을 걸면 서버가 처리 도중 죽었을 때 그 키는 24시간 동안 `PROCESSING`으로 남아 정상적인 재시도까지 막습니다. 반대로 30초 임대만 두고 완료 응답을 저장하지 않으면 재시도가 다시 결제를 실행합니다. 그래서 **처리 중 임대는 짧게, 완료 응답은 길게** 둡니다.

임대를 풀 때는 자신이 잡은 키인지 확인한 뒤 지워야 합니다. 확인과 삭제를 두 명령으로 나누면 그 사이 임대가 만료되고 다른 요청이 잡은 키를 지워 버릴 수 있으므로, Redis 문서가 안내하는 대로 Lua 스크립트로 비교와 삭제를 한 번에 실행합니다.

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
else
  return 0
end
```

다만 Redis의 `SET NX`가 보장하는 것은 **해당 Redis 인스턴스에 도달한 요청** 기준입니다. 마스터가 죽고 복제본이 승격되는 장애 순간에는 방금 기록한 키가 사라질 수 있습니다. [백엔드 2편]에서 다룬 Redlock의 한계와 같은 이유입니다. 그래서 Redis 선점은 1차 방어이고, 최종 방어선은 DB의 유니크 제약이어야 합니다.

### 3.2 DB 유니크 제약을 최종 방어선으로 둔다

Idempotency 기록을 DB 테이블로 두고 유니크 인덱스로 선점을 판단하면, Redis가 장애를 겪거나 서버가 여러 대여도 같은 키로 두 요청이 동시에 통과하는 일을 막을 수 있습니다.

```sql
CREATE TABLE idempotency_record (
    id              BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    owner_id        VARCHAR(64)  NOT NULL,
    operation       VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    request_hash    CHAR(64)     NOT NULL,
    status          VARCHAR(16)  NOT NULL,       -- PROCESSING, COMPLETED
    response_status INT          NULL,
    response_body   MEDIUMTEXT   NULL,
    created_at      DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at      DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
    expires_at      DATETIME(6)  NOT NULL,
    UNIQUE KEY uk_idempotency (owner_id, operation, idempotency_key),
    KEY idx_expires (expires_at)
);
```

처리 순서는 이렇습니다. 요청이 오면 가장 먼저 `INSERT`를 시도해 `PROCESSING` 행을 만듭니다. 성공하면 이 요청이 처리 권한을 잡은 것입니다. 유니크 위반(MySQL 1062, Spring에서는 `DuplicateKeyException`)이 나면 이미 누군가 잡은 키이므로, 기존 행을 읽어 지문과 상태를 확인합니다. 지문이 다르면 422, `COMPLETED`면 저장된 응답을 재생, `PROCESSING`이면 409입니다.

DB에서 선점을 시도할 때 빠지기 쉬운 함정이 트랜잭션입니다.

- **JPA에서 flush 시점 제약 위반을 같은 트랜잭션 안에서 잡고 계속 진행하면 안 됩니다.** 제약 위반 예외가 나면 영속성 컨텍스트와 트랜잭션이 rollback-only로 표시되어, 이후 작업이 커밋되지 않거나 `UnexpectedRollbackException`으로 끝납니다. 선점 시도는 `REQUIRES_NEW` 같은 별도 트랜잭션으로 분리하고, 충돌하면 그 트랜잭션을 버린 뒤 새 트랜잭션에서 기존 행을 읽습니다.
- MySQL(InnoDB)은 중복 키 오류가 나도 트랜잭션 전체를 중단시키지 않고 해당 문장만 실패하지만, PostgreSQL은 오류가 난 트랜잭션을 커밋할 수 없습니다. 같은 코드를 두 DB에서 돌릴 계획이라면 선점을 별도 트랜잭션으로 분리하는 설계가 양쪽 모두에서 안전합니다.
- `INSERT IGNORE`는 중복 키 말고 다른 오류(값 길이 초과, null 제약 등)까지 삼키므로 피합니다. 원하는 것은 "유니크 충돌"만 구분해서 처리하는 것입니다.

### 3.3 어디에 둘 것인가: 세 가지 선택지 비교

| 방식 | 일관성 | 처리 중 중복 차단 | 만료 정리 | 운영 부담 |
|---|---|---|---|---|
| DB 유니크 제약 | 커밋된 데이터 기준으로 강함 | `PROCESSING` 행을 읽어 409로 응답 | 만료 행 삭제 배치 필요 | 추가 인프라 없음, 결제 트랜잭션과 같은 DB면 원자성 확보에 유리 |
| Redis `SET NX PX` | 복제 지연과 장애 시 유실 가능 | 짧은 TTL 임대로 자연 해제 | TTL로 자동 삭제 | Redis 고가용성 구성 필요 |
| 하이브리드(Redis 선점 + DB 확정) | 강함 | 평소에는 Redis로 빠르게 차단 | TTL + 배치 | 둘 다 운영, 정합성 규칙을 문서화해야 함 |

결제 서비스가 이미 MySQL 같은 관계형 DB를 쓰고 있다면, **Idempotency 기록을 같은 DB에 두고 결제 트랜잭션과 함께 커밋**하는 구성이 가장 단순하면서 강합니다. Redis는 트래픽이 많아 DB 왕복을 줄여야 할 때 앞단에 얹는 선택으로 미루는 편이 좋습니다.

---

## 4. Spring Boot로 구현하는 처리 흐름

### 4.1 필터에서 키를 검증하고 본문을 캐시한다

요청 본문은 한 번 읽으면 스트림이 소진되어 컨트롤러가 다시 읽을 수 없습니다. 그래서 지문을 계산하려면 본문을 미리 읽어 보관하는 래퍼가 필요합니다. 필터에서 키와 본문 크기를 검증하고, 본문을 캐시한 래퍼로 요청을 넘깁니다.

```java
@Component
public class IdempotencyKeyFilter extends OncePerRequestFilter {
    private static final int MAX_BODY = 64 * 1024;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        if (!"POST".equals(req.getMethod()) || !req.getRequestURI().startsWith("/api/payments")) {
            chain.doFilter(req, res);
            return;
        }

        String key = req.getHeader("Idempotency-Key");
        if (key == null || key.isBlank() || key.length() > 255) {
            res.sendError(HttpServletResponse.SC_BAD_REQUEST, "Idempotency-Key 헤더가 필요합니다.");
            return;
        }

        byte[] body = req.getInputStream().readNBytes(MAX_BODY + 1);
        if (body.length > MAX_BODY) {
            res.sendError(HttpServletResponse.SC_REQUEST_ENTITY_TOO_LARGE);
            return;
        }

        // 본문을 다시 읽을 수 있도록 캐시한 래퍼로 교체한다.
        chain.doFilter(new CachedBodyRequest(req, body), res);
    }
}
```

지문은 이 필터에서 만든 `body`로 계산하거나, 컨트롤러가 역직렬화한 DTO를 정규화해 서비스에서 계산합니다. 후자가 필드 순서 변경에 덜 민감합니다. 어느 쪽이든 지문 계산은 순수 함수로 분리해 두고, 같은 요청이면 항상 같은 값이 나오는지 테스트로 고정해 둡니다.

### 4.2 상태 기계: 선점 → 처리 → 응답 저장

서비스의 핵심 흐름은 세 단계입니다. 선점(`tryClaim`), 처리(`payments.charge`), 완료 기록(`complete`)입니다. 선점과 완료는 각각 독립된 트랜잭션으로 실행해, 결제 처리의 성공·실패가 Idempotency 기록의 가시성을 결정하도록 합니다.

```java
@Service
public class PaymentFacade {
    private static final String OPERATION = "POST /payments";

    private final IdempotencyRepository idempotency;
    private final PaymentService payments;

    public PaymentResponse pay(String ownerId, String key, PaymentRequest req) {
        String hash = Fingerprint.of(OPERATION, req);

        Claim claim = idempotency.tryClaim(ownerId, OPERATION, key, hash); // REQUIRES_NEW
        switch (claim.state()) {
            case NEW -> { /* 이 요청이 처리한다 */ }
            case MISMATCH -> throw new IdempotencyKeyReuseException();          // 422
            case IN_PROGRESS -> throw new IdempotentRequestInProgressException(); // 409 + Retry-After
            case COMPLETED -> return claim.storedResponse();                     // 첫 응답 그대로
        }

        try {
            PaymentResponse response = payments.charge(ownerId, key, req); // 별도 트랜잭션에서 커밋
            idempotency.complete(ownerId, OPERATION, key, response);       // 상태 코드와 본문 저장
            return response;
        } catch (TransientFailure e) {
            idempotency.release(ownerId, OPERATION, key);                  // 같은 키로 재시도 허용
            throw e;
        }
    }
}
```

선점 쿼리는 유니크 인덱스에 `INSERT`를 던지고, 충돌하면 기존 행을 읽어 상태를 판정합니다.

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public Claim tryClaim(String ownerId, String op, String key, String hash) {
    try {
        jdbc.update("""
            INSERT INTO idempotency_record
                (owner_id, operation, idempotency_key, request_hash, status, expires_at)
            VALUES (?, ?, ?, ?, 'PROCESSING', DATE_ADD(NOW(6), INTERVAL 24 HOUR))
            """, ownerId, op, key, hash);
        return Claim.newClaim();
    } catch (DuplicateKeyException e) {
        Row row = jdbc.queryForObject("""
            SELECT request_hash, status, response_status, response_body
              FROM idempotency_record
             WHERE owner_id = ? AND operation = ? AND idempotency_key = ?
            """, rowMapper, ownerId, op, key);

        if (!row.requestHash().equals(hash)) {
            return Claim.mismatch();
        }
        if ("COMPLETED".equals(row.status())) {
            return Claim.completed(row.responseStatus(), row.responseBody());
        }
        return Claim.inProgress();
    }
}
```

여기서 4.3절의 복구 로직이 `PROCESSING`을 무조건 409로 돌려보내지 않고, 먼저 결제 테이블에서 결과를 확인하는 이유를 다룹니다. 그리고 `complete`는 결제 트랜잭션이 커밋된 **뒤에** 실행해야 합니다. 결제 트랜잭션 안에서 완료 기록까지 함께 커밋하면 둘이 원자적으로 묶이지만, 결제가 외부 PG 호출을 포함해 오래 걸리는 동안 Idempotency 행의 잠금이 유지됩니다. 결제 커밋 후 완료 기록을 남기고, 그 사이에 죽는 경우를 복구 경로로 메우는 편이 일반적입니다.

### 4.3 충돌과 복구: 남은 PROCESSING 레코드를 어떻게 다루나

가장 까다로운 상태는 "결제는 커밋됐는데 완료 기록을 쓰기 전에 프로세스가 죽은" 경우입니다. Idempotency 행은 `PROCESSING`인데 실제 결제는 이미 존재합니다. 이때 재시도에 409만 돌려주면 클라이언트는 영원히 결과를 알 수 없습니다.

해결의 열쇠는 **결제 테이블에도 같은 멱등성 키를 유니크 제약으로 걸어 두는 것**입니다.

```sql
CREATE TABLE payment (
    payment_id      BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    owner_id        VARCHAR(64)  NOT NULL,
    order_id        BIGINT       NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    amount          BIGINT       NOT NULL,
    currency        CHAR(3)      NOT NULL,
    status          VARCHAR(20)  NOT NULL,
    created_at      DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    UNIQUE KEY uk_payment_idempotency (owner_id, idempotency_key)
);
```

이 제약이 있으면 다음 두 가지가 가능해집니다.

- **복구 조회**: `PROCESSING` 행의 `updated_at`이 임대 시간(예: 60초)을 넘겼다면, 먼저 `payment` 테이블에서 같은 키의 결제를 찾습니다. 있으면 그 결과로 Idempotency 행을 `COMPLETED`로 마감하고 응답을 재생합니다. 없으면 다른 요청이 처리 중이거나 죽은 것이므로, 같은 키로 결제를 다시 실행합니다. PG에도 같은 키를 보냈다면(4.4절) 이 재실행은 두 번째 청구가 아니라 첫 결과를 확인하는 동작이 됩니다.
- **이중 방어**: Idempotency 기록을 잘못 지웠거나 TTL이 만료된 뒤 같은 키로 요청이 와도, `payment` 테이블의 유니크 제약이 두 번째 결제 행 생성을 막습니다. 두 번째 요청은 제약 위반을 잡아 기존 결제를 반환하게 됩니다.

이 구조에서 Idempotency 테이블은 빠른 응답 재생을 위한 캐시에 가깝고, 실제 중복 차단의 최종 보장은 결제 테이블의 유니크 제약이 맡습니다.

### 4.4 다운스트림에 같은 키를 넘긴다

서버가 Idempotency-Key를 받아 결제를 한 번만 실행한다고 해도, 그 안에서 호출하는 PG(결제 게이트웨이)까지 요청이 중복될 수 있습니다. 서버가 PG에 승인 요청을 보내고 응답을 받기 전에 타임아웃이 나면, 서버 입장에서는 "승인됐는지 모름"이고 재시도 때 PG를 다시 호출하게 됩니다. 이때 PG에 같은 키를 전달하지 않았다면 카드 승인은 두 번 일어납니다.

Stripe은 `Idempotency-Key` 헤더로, PayPal은 `PayPal-Request-Id` 헤더로 같은 기능을 제공합니다. 결제 요청을 PG에 넘길 때 **부모 Idempotency-Key에서 결정적으로 자식 키를 만들어** 전달하면, 서버가 재시도하든 복구 잡이 재실행하든 PG에는 항상 같은 키가 도착합니다.

```java
// 같은 부모 키와 단계 이름이면 항상 같은 자식 키가 나온다.
String pgKey = hmacSha256Hex(pgSecret, key + ":pg-charge").substring(0, 32);

ChargeResult result = pgClient.charge(pgKey, amount, currency);
```

자식 키를 `UUID.randomUUID()`로 매번 새로 만들면 PG 입장에서 매번 새 결제 요청이 되어 이중 청구를 막지 못합니다. 반대로 부모 키를 그대로 PG에 넘기면 서버 내부 사정이 노출되고 PG의 키 형식 제약과 부딪힐 수 있으므로, HMAC처럼 비밀 값을 섞어 결정적으로 파생하는 편이 좋습니다. PG가 키를 보관하는 기간(Stripe API v1은 키를 최소 24시간 보관)보다 늦은 복구 재실행은 PG에서 새 요청으로 취급될 수 있으므로, 복구 잡의 지연 상한을 그 안에 두어야 합니다.

---

## 5. 실무 함정 다섯 가지

### 5.1 재시도할 때마다 키를 새로 만드는 클라이언트

가장 흔한 실패는 서버가 아니라 클라이언트에서 나옵니다. 재시도 루프 안에서 키를 생성하면 매 시도가 새 요청이 되어 서버의 멱등성 장치는 아무 일도 하지 않습니다.

```java
// 잘못된 예: 재시도할 때마다 새 키
for (int i = 0; i < 3; i++) {
    String key = UUID.randomUUID().toString();
    post("/api/payments", key, body);
}

// 올바른 예: 사용자 의도 하나에 키 하나, 재시도는 같은 키
String key = UUID.randomUUID().toString();
for (int i = 0; i < 3; i++) {
    post("/api/payments", key, body);
}
```

키는 '결제 버튼을 눌러 주문을 확정한 순간'처럼 **사용자 의도 하나에 한 번** 만들어야 합니다. 클라이언트가 키를 서버에서 받아 쓰는 구조도 지양합니다. 키를 만들기 위한 요청이 하나 더 늘고, 그 요청이 실패하면 같은 문제가 반복됩니다.

### 5.2 커밋과 응답 저장 사이의 틈

4.2절의 `payments.charge`와 `idempotency.complete`는 두 개의 트랜잭션입니다. 결제 커밋과 완료 기록 사이에 프로세스가 죽거나, 완료 기록 저장이 실패하면 `PROCESSING` 상태가 남습니다. 이 틈을 메우는 것이 4.3절의 복구 조회이고, 이를 위해 결제 테이블의 `idempotency_key` 유니크 제약이 필요합니다.

또 한 가지 놓치기 쉬운 점은 **완료 기록보다 결제 커밋이 먼저** 커밋되어야 한다는 것입니다. 순서를 바꿔 "완료" 기록을 먼저 남기고 결제 커밋이 실패하면, 클라이언트는 존재하지 않는 결제의 성공 응답을 받게 됩니다.

### 5.3 키 스코프와 보안

IETF 초안의 보안 고려사항은 키를 검증하지 않으면 인젝션과 데이터 유출로 이어질 수 있다고 경고합니다. 구현 시 다음을 지킵니다.

- 조회 키는 `(owner_id, operation, idempotency_key)` 복합 키로 구성하고, `owner_id`는 인증 토큰에서 꺼내 요청 본문 값으로 받지 않습니다.
- 키 형식을 고정(예: 1~255자의 `[A-Za-z0-9_-]`)하고 검증한 뒤 사용합니다.
- 민감 정보를 키에 넣지 않습니다. Stripe 문서도 이메일이나 개인 식별자를 키로 쓰지 말라고 안내합니다.
- 키는 로그에 마스킹해서 남깁니다.

### 5.4 보관 기간과 '만료 후 재시도'

IETF 초안은 리소스가 키의 만료 정책을 정해 문서로 공개하도록 권합니다. Stripe API v1은 키를 최소 24시간 보관한 뒤 제거하고, 제거된 뒤 같은 키로 요청이 오면 새 요청으로 처리합니다. 자연히 "24시간 뒤에 도착한 재시도"는 두 번째 결제가 될 수 있습니다.

보관 기간은 **클라이언트가 재시도할 수 있는 최대 시간과 비동기 후속 처리 시간보다 길게** 잡아야 합니다. 카드 승인과 정산처럼 돈이 걸린 흐름은 24시간을 넘겨 며칠 단위로 두는 것도 방법입니다. 다만 보관 기간을 늘리면 저장소가 커지므로, 만료 행은 `expires_at` 인덱스로 조금씩 나눠 삭제하고, 결제 기록은 별도 법정 보관 기간에 따라 남깁니다.

### 5.5 4xx·5xx를 저장할 것인가

첫 요청이 실패했을 때 그 실패 응답을 저장할지 여부는 정책에 따라 갈립니다. Stripe API v1은 엔드포인트 실행이 시작된 뒤의 상태 코드와 본문을 저장하며 500 오류도 저장합니다. 반면 파라미터 검증 실패나 동시 요청 충돌은 엔드포인트가 시작되지 않았으므로 저장하지 않습니다.

| 첫 요청 결과 | 예 | 저장 여부 | 같은 키 재시도 시 |
|---|---|---|---|
| 성공 2xx | 결제 승인 | 저장 | 저장한 상태 코드와 본문 재생 |
| 확정된 비즈니스 거절 | 잔액 부족, 한도 초과 | 저장(정책) | 같은 거절 응답 재생 |
| 요청 검증 실패 4xx | 필수 값 누락 | 저장 안 함, 선점 해제 | 클라이언트가 고쳐 같은 키로 재요청 |
| 일시 오류 5xx·타임아웃 | PG 타임아웃 | 정책에 따라 | 저장하지 않았다면 같은 키로 재실행(PG에 같은 키 필수) |
| 처리 중 | 동시 재시도 | 해당 없음 | 409 Conflict + `Retry-After` |

5xx를 저장하면 재시도가 안전해지는 대신 일시 오류에서 복구되지 않습니다. 저장하지 않으면 복구되지만, 다운스트림이 멱등하지 않다면 재실행이 위험합니다. 다운스트림에 키를 전달해 멱등하게 만들어 두었다면 5xx는 저장하지 않고 같은 키로 재실행하는 편이 운영에 유리합니다.

---

## 6. 운영 체크리스트

- **지표**: 키 충돌 수, 409·422 응답 비율, `PROCESSING` 상태로 임대 시간을 넘긴 행 수를 모니터링합니다. 409가 갑자기 늘면 클라이언트가 병렬 재시도를 보내고 있다는 신호이고, 422가 늘면 클라이언트가 같은 키에 다른 본문을 보내고 있다는 신호입니다.
- **복구 잡**: 오래된 `PROCESSING` 행을 주기적으로 훑어 결제 테이블과 대조하고 마감합니다. 이 잡이 없으면 4.3절의 복구가 수동 작업이 됩니다.
- **정리 배치**: `expires_at`이 지난 행을 작은 단위로 삭제합니다. 한 번에 큰 `DELETE`를 실행하면 잠금과 복제 지연이 생깁니다.
- **재시도 예산**: 클라이언트 재시도 횟수와 간격(지수 백오프와 지터)을 정하고, 409·5xx에만 재시도하며 4xx(422 포함)는 재시도하지 않습니다.
- **키 보관 정책 문서화**: 키 최대 길이, 허용 문자, 보관 기간, 응답 재생 여부를 API 문서에 적습니다. IETF 초안도 리소스가 이 정책을 공개하도록 요구합니다.
- **테스트**: 같은 키로 동시에 두 요청을 보내 정확히 하나만 결제되는지, 커밋 직후 완료 기록을 지우고 재시도했을 때 복구 조회가 동작하는지, 키를 만료시킨 뒤 요청했을 때 결제 테이블 유니크 제약이 막는지 시나리오 테스트로 고정합니다.

---

## 7. 결론: 멱등성 키는 계약이고, 보장은 세 겹이다

멱등성 키 API는 헤더 하나를 추가하는 일이 아닙니다. 클라이언트가 의도 하나에 키 하나를 붙여 재시도하고, 서버는 키와 요청 지문으로 같은 요청인지 확인해 첫 응답을 재생하며, 처리 중인 요청은 409로, 다른 본문의 재사용은 422로 거절한다는 **계약**입니다.

그리고 실제로 이중 결제를 막는 보장은 세 겹으로 세워야 합니다. 첫째, Idempotency 기록으로 완료된 응답을 재생하고 처리 중 중복을 차단합니다. 둘째, 결제 테이블의 유니크 제약으로 기록이 유실되거나 만료된 뒤에도 두 번째 결제 행이 생기지 않게 합니다. 셋째, 부모 키에서 결정적으로 파생한 키를 결제 게이트웨이까지 전달해 서버 바깥의 중복 청구도 막습니다.

세 겹 중 하나만 빠져도 사고는 그 틈으로 납니다. Redis가 빨라서, 또는 유니크 제약이 있어서 나머지 한 겹을 생략하지 마십시오.

IdempotencyKey, 멱등성, 결제시스템, SpringBoot, Redis, 분산시스템, 백엔드설계
