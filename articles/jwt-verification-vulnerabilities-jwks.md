# [보안 심화] JWT 검증 취약점 대응: alg none, RS256/HS256 알고리즘 혼동, 약한 시크릿과 JWKS 키 회전 점검

JWT는 서명이 붙어 있으니 안전하다고 흔히 말하지만, 그 서명이 의미를 가지려면 검증기가 토큰 헤더의 `alg`를 그대로 믿지 않고, 알고리즘마다 맞는 키 타입만 쓰고, 충분한 엔트로피의 키를 사용하고, 신뢰하는 JWKS 안에서 `kid`로 키를 고르고, `iss`·`aud`·`exp` 같은 클레임을 모두 확인해야 합니다. 이 중 하나라도 빠지면 공격자는 서명을 깨는 cryptographic 공격 없이도 관리자 토큰을 위조할 수 있습니다. 실제로 `alg`를 `none`으로 바꾸는 공격, RSA 공개키를 HS256 시크릿처럼 쓰게 만드는 알고리즘 혼동, `secret` 같은 약한 시크릿에 대한 오프라인 사전 공격, 키 회전 중 `kid`와 JWKS 캐시가 어긋나서 생기는 인증 장애가 오래된 라이브러리와 설정 실수에서 반복해서 나옵니다.

본 아티클에서는 RFC 7515(JWS), RFC 7517(JWK), RFC 7518(JWA), RFC 7519(JWT), RFC 8725(JWT BCP)와 OWASP JWT Cheat Sheet를 기준으로 검증기가 어느 지점에서 공격자 입력을 신뢰하게 되는지 나누고, Spring Security 7.2.1·Spring Boot 4.2.1·Nimbus JOSE+JWT·jjwt 0.13.0의 문서와 소스가 실제로 어떤 기본값과 검사를 하는지 확인한 뒤, 설정 점검표와 JWKS 키 회전 절차, 음성 테스트 목록까지 정리합니다.

이 글의 근거는 2027-01-02에 확인한 RFC 원문(7515, 7517, 7518, 7519, 8725), OWASP CheatSheetSeries의 JSON Web Token Cheat Sheet, NVD의 CVE 기록(CVE-2015-9235, CVE-2018-0114, CVE-2022-21449, CVE-2022-29217, CVE-2023-48223), Spring Security 7.2.1과 Spring Boot 4.2.1 공식 문서·태그 소스, Nimbus JOSE+JWT 최신 공개판(10.11.1, 2026-12-10) 소스, jjwt 0.13.0 README와 소스입니다. 필자가 취약한 서버를 직접 띄워 공격을 재현하거나 부하·벤치마크를 측정한 값은 없으며, 본문의 숫자는 스펙에 적힌 요구사항과 라이브러리 소스에 정의된 기본값입니다.

---

## 1. JWT 검증이 뚫리는 지점을 먼저 지도로 그린다

### 1.1 검증은 "서명 확인" 한 줄이 아니다

JWS Compact Serialization은 `BASE64URL(UTF8(헤더)) || '.' || BASE64URL(페이로드) || '.' || BASE64URL(서명)` 구조입니다(RFC 7515 7.1절). 서명을 검증하기 전의 헤더와 페이로드는 그냥 Base64URL로 인코딩된 JSON이고, 누구나 만들 수 있습니다. 검증기는 이 공격자 입력을 읽어서 "어떤 알고리즘인지", "어느 키로 검증할지", "어떤 클레임이 유효한지"를 판단해야 합니다.

RFC 7519 7.2절은 JWT 검증 절차를 나열하면서, 어느 단계든 실패하면 토큰을 반드시 거부해야 한다고 적습니다. RFC 7515 5.2절도 JWS 검증 단계를 정의하며, 특히 4단계에서 JOSE 헤더에 중복된 헤더 파라미터 이름이 없어야 한다고 요구합니다. 즉 검증은 다음 여섯 가지 질문에 모두 답하는 과정입니다.

| 단계 | 검증기가 확인하는 것 | 공격자가 제어하는 입력 | 빠지면 생기는 일 |
|---|---|---|---|
| 헤더 파싱 | Base64URL·UTF-8·JSON 유효성, 중복 헤더 이름 없음 | 헤더 전체 | 파서마다 다른 값을 읽는 파서 불일치 |
| 알고리즘 허용 | 애플리케이션이 허용한 `alg` 목록에 포함되는가 | `alg` | `none` 수용, 알고리즘 혼동 |
| 키 선택 | 신뢰하는 JWKS 안에서 `kid`·`alg`·`use`로 키를 고르는가 | `kid`, `jku`, `jwk`, `x5u` | 공격자 키 수용, 주입, SSRF |
| 서명 검증 | 고른 키 타입이 알고리즘과 맞고 서명이 유효한가 | 서명 값 | 위조 토큰 수용 |
| 클레임 검증 | `exp`·`nbf`·`iss`·`aud`·`typ`이 기대와 맞는가 | 모든 클레임 | 만료 토큰 재사용, 다른 서비스 토큰 치환 |
| 거부 처리 | 위 항목 중 하나라도 실패하면 401로 끝내는가 | 없음 | 예외를 삼키고 통과 |

이 표에서 공격자가 제어하는 칸이 다섯 개나 된다는 점이 핵심입니다. 검증기가 `alg`나 `kid`를 "힌트"로만 쓰고 신뢰 경계 안의 허용 목록과 JWKS에 대조하지 않으면, 다섯 칸이 모두 공격 표면이 됩니다.

### 1.2 RFC 8725가 요구하는 최소선

RFC 8725(JSON Web Token Best Current Practices, BCP 225)는 JWT 구현에서 반복적으로 발생한 사고를 바탕으로 최소 요구사항을 명시합니다. 본문과 직접 관련된 조항만 추리면 다음과 같습니다.

- **3.1절(알고리즘 검증)**: 라이브러리는 호출자가 지원 알고리즘 집합을 지정할 수 있어야 하고, 그 밖의 알고리즘을 암호 연산에 쓰면 안 됩니다. 라이브러리는 `alg` 헤더가 실제 암호 연산에 사용한 알고리즘과 같은지 확인해야 하며, 각 키는 정확히 하나의 알고리즘에만 쓰여야 하고 이를 검사해야 합니다.
- **3.2절(적절한 알고리즘 사용)**: 애플리케이션은 현재 안전한 알고리즘만 허용해야 하고, JWS 검증에 성공하더라도 그 알고리즘이 애플리케이션에 허용되지 않으면 토큰을 무효로 봐야 합니다(RFC 7515 5.2절 인용). `none`은 TLS 같은 다른 수단으로 무결성이 이미 보호되는 경우에만 쓰고, 라이브러리는 호출자가 명시적으로 요청하지 않는 한 `none` JWT를 생성하거나 소비하지 말아야 합니다(SHOULD NOT).
- **3.5절(충분한 키 엔트로피)**: 사람이 외우기 쉬운 비밀번호를 HS256 같은 keyed-MAC 키로 직접 쓰면 안 됩니다(MUST NOT).
- **3.8절(발급자와 주체 검증)**: `iss`가 있으면 서명에 사용한 키가 그 발급자 소유인지 확인해야 하고, 아니면 거부해야 합니다. `sub`도 유효한 값인지 확인해야 합니다.
- **3.9절(대상 검증)**: 같은 발급자가 여러 수신자에게 토큰을 발급할 수 있으면 `aud`를 요구하고, 수신자 자신이 없으면 거부해야 합니다.
- **3.10절(수신 클레임 불신)**: `kid`를 조회에 쓸 때 SQL·LDAP 주입이 없도록 검증·정제해야 하고, `jku`·`x5u` 헤더의 URL을 그대로 따라가면 SSRF가 될 수 있으므로 허용 목록과 쿠키 미전송 같은 보호가 필요합니다.
- **3.11절·3.12절(명시적 타입과 상호 배타적 검증)**: 한 발급자가 여러 종류의 JWT를 발급하면 `typ` 명시 타입, 서로 다른 키, 다른 필수 클레임, 다른 `aud`, 다른 `iss` 같은 수단으로 토큰 종류를 구분해야 합니다.

아래 네 장은 이 최소선이 실제로 어떻게 깨지는지, 그리고 각 라이브러리가 어디까지 기본으로 막아 주는지를 봅니다.

---

## 2. alg none: "서명 없음"을 서명으로 착각하는 문제

### 2.1 표준에서 말하는 none의 의미

RFC 7518 3.6절은 서명이 없는 Unsecured JWS를 정의합니다. `alg` 값이 `none`이고, JWS Signature 값은 반드시 빈 옥텟열이어야 하며, 수신자는 서명 값이 정말 빈 값인지 확인해야 합니다. 같은 절은 "Unsecured JWS를 지원하는 구현은 애플리케이션이 특정 객체에 대해 무결성 보호가 필요 없다고 명시한 경우가 아니면 유효한 것으로 받아들이면 안 된다(MUST NOT)", "구현은 기본적으로 Unsecured JWS를 받아들이면 안 된다(MUST NOT)", "다운그레이드 공격을 막기 위해 전역 설정으로 허용을 표시하면 안 되고 객체별로 허용해야 한다"고 적습니다.

RFC 8725 3.2절은 조금 더 완곡하지만 방향은 같습니다. `none`은 TLS처럼 다른 계층이 무결성을 보장하는 상황에서만 수용 가능하고, 라이브러리는 호출자가 명시적으로 요청하지 않으면 `none` JWT를 소비해서는 안 된다(SHOULD NOT)는 것입니다.

### 2.2 공격은 어떻게 성립하는가

공격자는 정상 토큰에서 헤더의 `alg`를 `none`으로 바꾸고 페이로드의 `sub`를 `admin` 같은 값으로 바꾼 뒤 서명 부분을 비웁니다. 헤더와 페이로드는 그냥 Base64URL JSON이므로 다시 인코딩하면 끝입니다. 검증기가 "`alg`가 `none`이면 서명 검사는 생략"하는 초기 라이브러리 기본 동작을 갖고 있거나, 직접 만든 코드가 `decode` 계열 함수로 페이로드만 꺼내 쓰면 이 토큰이 유효한 토큰으로 통과합니다.

JWT의 서명·만료·무상태 장점을 정리한 기존 글([JWT 방식이 고보안으로 간주되는 이유](https://find-marshmello.tistory.com/133))도 있지만, 그 장점은 검증이 제대로 설정됐을 때만 성립합니다. 2015년 Auth0 보안 블로그("Critical vulnerabilities in JSON Web Token libraries")는 이런 문제를 공개했습니다. 일부 라이브러리가 `none` 알고리즘으로 서명된 토큰을 "서명 검증을 통과한 토큰"으로 취급했고, 당시 `node-jsonwebtoken`, `pyjwt`, `namshi/jose`, `php-jwt`, `jsjwt` 등이 비대칭 키와 함께 쓰일 때 영향을 받았습니다. 이후 라이브러리들은 `none`을 기본 거부하는 방향으로 바뀌었지만, 조건은 "최근 구현체"입니다. 오래된 의존성, 사내에서 만든 얇은 래퍼, 검증 대신 디코딩만 하는 API 게이트웨이·로그 수집기·분석 파이프라인은 여전히 이 지점에서 뚫릴 수 있습니다.

### 2.3 현재 라이브러리는 어디까지 막아 주는가

2027-01-02 기준으로 확인한 최신 라이브러리들은 `none`을 기본으로 거부합니다. 다만 거부하는 위치와 방식이 달라서, 설정에 따라 다시 열릴 수 있는 곳을 알아 둘 필요가 있습니다.

| 라이브러리 | `none`(Unsecured JWS) 기본 동작 | 명시적으로 허용하는 방법 | 설정 점검 포인트 |
|---|---|---|---|
| Nimbus JOSE+JWT `DefaultJWTProcessor` | `PlainJWT`를 받으면 `BadJOSEException("Unsecured (plain) JWTs are rejected, extend class to handle")`로 거부 | 기본 제공 경로 없음. 하위 클래스로 `process(PlainJWT)`를 재정의해야 함 | `DefaultJWTProcessor`를 직접 확장한 코드가 있는지 검색 |
| jjwt 0.13.0 `DefaultJwtParser` | `alg`가 `none`이면 `UnsupportedJwtException`으로 거부. 거부 메시지가 RFC 7518 3.6절을 근거로 밝힘 | `JwtParserBuilder.unsecured()`를 호출해야만 파싱. 이때도 `crit` 헤더가 있으면 `MalformedJwtException` | `unsecured()` 호출이 코드에 있는지 검색 |
| Spring Security 7.2.1 `NimbusJwtDecoder` | Nimbus `DefaultJWTProcessor`를 사용하므로 `PlainJWT`를 `BadJOSEException`으로 거부 | 해당 없음 | 커스텀 `JwtDecoder` 빈이 있는지, `jwtProcessorCustomizer`로 검사를 끄지 않았는지 확인 |

여기서 주의할 점은 `none` 차단이 "라이브러리 버전"만으로 끝나지 않는다는 것입니다. Nimbus를 직접 쓴다면 `DefaultJWTProcessor`를 상속해 Unsecured JWT를 처리하도록 만든 코드가 없는지 봐야 하고, jjwt를 쓴다면 `unsecured()` 호출과 `parse` 계열 메서드 선택을 확인해야 합니다. jjwt는 `parseSignedClaims`로 서명된 JWT를 파싱하도록 타입을 나눠 두었는데, 서명된 토큰 자리에 `alg=none` 토큰을 넣으면 `UnsupportedJwtException`이 납니다.

### 2.4 직접 만든 검증 코드에서 특히 자주 보는 실수

라이브러리 기본값이 안전해져도 실무 사고는 대개 라이브러리 밖에서 생깁니다.

- **페이로드 디코딩을 검증으로 착각**: JWT를 로그·라우팅·분석 목적으로 디코딩한 뒤 그 클레임을 인가에 그대로 쓰는 코드. `decode`는 서명을 확인하지 않습니다.
- **검증 예외를 삼키는 코드**: `try { parse } catch (Exception e) { log.warn(...) }` 뒤에 클레임을 계속 사용하는 코드.
- **외부 API 응답의 JWT를 검증 없이 신뢰**: 사내 서비스 간 호출이라도 네트워크 경계 안에서 토큰을 재사용하면, 경계 안의 다른 서비스가 위조 토큰을 만들 수 있습니다.
- **디버그용 우회 플래그**: `verify=false`, `skip-signature`, `unsafeDecode` 같은 옵션이 운영 프로필에 남는 경우.

점검은 간단한 음성 테스트로 끝낼 수 있습니다. 정상 토큰과 같은 클레임을 가진 `alg=none` 토큰을 만들었을 때(서명 부분은 빈 문자열, 끝의 점은 유지), 모든 보호된 엔드포인트가 401을 돌려주어야 합니다. 하나라도 200이 나오면 그 경로는 검증을 건너뛰고 있습니다.
---

## 3. RS256/HS256 알고리즘 혼동: 공개키를 시크릿으로 쓰게 만드는 문제

### 3.1 원리: 같은 키 바이트를 두 알고리즘이 전혀 다르게 해석한다

비대칭 서명(RS256, ES256 등)은 발급자의 개인키로 서명하고 검증자는 공개키로 확인합니다. 공개키는 이름 그대로 공개되어도 안전하며, 실제로 OIDC의 JWKS 엔드포인트나 인증서로 누구나 받을 수 있습니다. 반대로 HS256은 HMAC-SHA256이고, 서명과 검증에 같은 공유 시크릿을 씁니다. 서명을 만들려면 시크릿을 알아야 합니다.

알고리즘 혼동(key confusion, algorithm confusion)은 검증기가 둘을 섞어 쓸 때 성립합니다. 서비스가 원래 RS256용 RSA 공개키를 갖고 있고 `kid`로 JWKS에서 키를 고르는 구조인데, 공격자가 토큰 헤더의 `alg`를 `HS256`으로 바꾸고 서명을 HMAC-SHA256으로 다시 계산합니다. 이때 HMAC 키로는 서비스가 가진 RSA 공개키의 바이트(PEM 문자열 등)를 그대로 씁니다. 검증기가 헤더의 `alg`를 믿고 "HS256이니 이 키를 HMAC 시크릿으로 쓴다"고 해석하면, 시크릿은 이미 공개된 값이므로 공격자가 계산한 서명이 맞아떨어집니다. 결과적으로 공격자는 임의의 클레임을 가진 토큰을 아무 제약 없이 발급할 수 있습니다.

이 문제는 RSA나 SHA-256이 깨진 것이 아닙니다. 검증기가 **알고리즘과 키 타입의 결합을 확인하지 않고, 토큰 헤더의 `alg`가 검증 방식까지 결정하게 두었기 때문**입니다. RFC 8725 3.1절이 "각 키는 정확히 하나의 알고리즘에만 쓰여야 하고 이를 암호 연산 시 확인해야 한다"고 요구하는 이유가 여기 있습니다.

> 알고리즘 혼동은 암호가 깨진 문제가 아니라, 토큰이 보낸 `alg`에 검증기가 키 해석과 검증 방식을 맡긴 설정 문제입니다. 허용 알고리즘은 애플리케이션이 정하고, 키 타입은 알고리즘과 따로 확인해야 합니다.

### 3.2 실제로 공개된 사례와 CVE

알고리즘 혼동은 특정 언어에 국한되지 않고 반복적으로 나왔습니다. 2027-01-02에 NVD에서 확인한 기록은 다음과 같습니다.

| CVE | 대상 | 공개 시점 | 내용 |
|---|---|---|---|
| CVE-2015-9235 | `jsonwebtoken` npm 패키지 4.2.2 미만 | 2018-05-29 | 비대칭 키(RS/ES 계열)로 검증하려는데 공격자가 HS 계열 대칭 알고리즘으로 서명한 토큰을 보내면 검증을 우회할 수 있음 |
| CVE-2018-0114 | Cisco `node-jose` 0.11.0 미만 | 2018-01-04 | 토큰 헤더에 공격자 공개키(`jwk`)를 넣고 그에 맞는 개인키로 서명하면, 라이브러리가 헤더의 내장 키를 신뢰해 검증을 통과시킴 |
| CVE-2022-29217 | PyJWT 2.4.0 미만 | 2022-05-24 | `algorithms=jwt.algorithms.get_default_algorithms()`처럼 전체 알고리즘을 허용한 경우 공개키 형식에 따라 키 혼동이 가능 |
| CVE-2023-48223 | `fast-jwt` 3.3.2 미만 | 2023-11-20 | `BEGIN RSA PUBLIC KEY` 형식 공개키를 쓸 때 HS256 토큰을 공개키로 서명해 검증을 통과시킬 수 있음 |
| CVE-2022-21449 | Oracle Java SE 17.0.2·18, GraalVM EE 21.3.1·22.0.0.2 | 2022-04-19 | ECDSA 검증 구현이 빈 서명(r=0, s=0)을 유효로 받아들여 ES256 JWT 위조가 가능했음. 2022년 4월 CPU에서 수정 |

앞의 네 건은 전부 "검증기가 토큰의 `alg`에 따라 키 타입 검사를 건너뛰거나, 헤더에 담긴 키를 신뢰했거나, 허용 알고리즘을 너무 넓게 잡았던" 유형입니다. 마지막 CVE-2022-21449는 알고리즘 혼동이 아니라 검증 구현 자체의 결함이지만, 교훈은 같습니다. JWT 검증의 안전성은 애플리케이션 설정만이 아니라 **JDK와 암호 프로바이더의 패치 수준**에도 달려 있습니다.

### 3.3 안전한 설정: 알고리즘은 애플리케이션이 고정한다

RFC 7515 5.2절은 "어떤 알고리즘을 어떤 맥락에서 쓸지는 애플리케이션이 정하는 것이며, JWS가 성공적으로 검증되었더라도 그 알고리즘이 애플리케이션에 허용되지 않으면 무효로 봐야 한다"고 적습니다. 구체적으로 라이브러리마다 다음과 같은 고정 장치가 있습니다.

**Spring Boot / Spring Security**

Spring Security 공식 문서는 "기본적으로 `NimbusJwtDecoder`와 Resource Server는 RS256으로만 토큰을 신뢰하고 검증한다"고 명시합니다. Spring Boot 4.2.1의 `OAuth2ResourceServerProperties`에서도 `spring.security.oauth2.resourceserver.jwt.jws-algorithms` 기본값이 `["RS256"]`입니다. 즉 RS256만 쓰는 서비스는 기본 설정이 이미 좁게 고정되어 있고, ES256·PS256 같은 다른 알고리즘을 쓸 때만 명시적으로 넓혀야 합니다.

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
          jwk-set-uri: https://auth.example.com/.well-known/jwks.json
          jws-algorithms: RS256
          audiences: https://api.example.com
```

`issuer-uri`로 시작하면 `NimbusJwtDecoder.withIssuerLocation(issuer)`가 OIDC/OAuth 메타데이터에서 `jwks_uri`를 찾고, JWK Set에 있는 공개 서명 키의 `alg`에서 허용 알고리즘을 뽑습니다(`JwtDecoderProviderConfigurationUtils.getJWSAlgorithms`). JWK에 `alg`가 있으면 그 알고리즘만, 없으면 RSA 키는 RSA 계열 전체, EC 키는 EC 계열 전체를 허용합니다. JWK에 `alg`가 비어 있는 키가 많다면 이 발견 방식은 생각보다 넓게 잡히므로, 운영에서는 `jws-algorithms: RS256`처럼 한 줄로 고정하는 편이 안전합니다.

알고리즘 선택 자체도 정기적으로 재검토할 항목입니다. 2027-01-02에 확인한 OWASP JWT Cheat Sheet는 기존 RSASSA-PKCS1-v1_5(`RS256` 등)와 `ES256`(P-256)을 더 이상 권장하지 않고, 서명 알고리즘으로 `PS256`·`PS384`·`PS512` 계열과 `ES384`를 우선하도록 표를 갱신해 두었습니다. 이는 검증 취약점과 별개인 알고리즘 수명주기 문제이므로, 라이브러리와 인증 서버가 지원하는 범위 안에서 `jws-algorithms`와 발급기 알고리즘을 함께 옮기는 계획을 세웁니다.

Nimbus를 직접 쓸 때는 허용 알고리즘을 담은 `JWSVerificationKeySelector`를 만듭니다. 소스를 보면 이 선택기는 헤더의 `alg`가 허용 집합에 없으면 키 후보 목록을 비워 돌려주므로(`selectJWSKeys`), 서명 검증 전에 알고리즘 단계에서 거부됩니다. 또 `JWKMatcher.forJWSHeader`가 알고리즘에 맞는 `kty`(RSA는 RSA 키, HS256은 oct 키)만 매칭하므로 공개키가 HMAC 쪽으로 넘어가지 않습니다.

```java
JWKSource<SecurityContext> jwkSource = JWKSourceBuilder.<SecurityContext>create(new URL(jwksUri))
        .cache(5 * 60 * 1000L, 15 * 1000L) // TTL 5분, 갱신 대기 15초
        .refreshAheadCache(false)
        .rateLimited(30 * 1000L)           // kid 미스 재조회 최소 간격 30초
        .build();

ConfigurableJWTProcessor<SecurityContext> processor = new DefaultJWTProcessor<>();
processor.setJWSTypeVerifier(new DefaultJOSEObjectTypeVerifier<>(JOSEObjectType.JWT, null));
processor.setJWSKeySelector(new JWSVerificationKeySelector<>(
        Set.of(JWSAlgorithm.RS256), jwkSource));
```

**jjwt**

jjwt는 0.12.0부터 `verifyWith(SecretKey)`와 `verifyWith(PublicKey)`로 키 타입을 나눴고, 검증 시 헤더 `alg`에 맞지 않는 키 타입이 들어오면 `UnsupportedJwtException`으로 거부합니다. 예를 들어 HS256 토큰에 RSA `PublicKey`를 `verifyWith`로 넘기면 `InvalidKeyException`이 `UnsupportedJwtException`으로 감싸져 "provided key may not be used to verify HS256 signatures"라는 메시지가 나옵니다. README도 공개키로는 서명할 수 없고(`InvalidKeyException`), 약한 키는 `WeakKeyException`으로 거부한다고 명시합니다.

```java
// HS256: 256비트 이상 CSPRNG 키를 주입한다
SecretKey key = Jwts.SIG.HS256.key().build();

Jws<Claims> jws = Jwts.parser()
        .verifyWith(key)
        .requireIssuer("https://auth.example.com")
        .requireAudience("https://api.example.com")
        .build()
        .parseSignedClaims(token);
```

**피해야 할 패턴**

```java
// 취약한 개념 예시: 헤더 alg에 따라 키 해석을 바꾸는 자체 검증기
String alg = parseHeader(token).get("alg").asText();
byte[] publicKeyBytes = publicKeyPem.getBytes(StandardCharsets.UTF_8); // 모두에게 공개된 값

if ("RS256".equals(alg)) {
    return verifyRsa(token, publicKey);
} else if ("HS256".equals(alg)) {
    return verifyHmac(token, publicKeyBytes); // 공개키를 HMAC 시크릿으로 사용: 누구나 서명 가능
}
```

이런 코드가 라이브러리 안에 이미 있다면 버전을 올리거나, 라이브러리를 쓰더라도 허용 알고리즘을 넘기지 않는 호출(`algorithms=jwt.algorithms.get_default_algorithms()` 같은 형태)을 찾아 고쳐야 합니다. 점검 기준은 간단합니다. "토큰의 `alg`를 검증 전에 읽더라도, 그 값을 허용 목록과 대조한 뒤 그 외에는 즉시 거부하는가", 그리고 "키 타입과 알고리즘이 어긋나면 서명 계산 전에 거부하는가"입니다.

---

## 4. 약한 시크릿과 키 관리 실패

### 4.1 HS256 시크릿의 최소 조건

대칭 서명을 쓸 때는 키 엔트로피가 곧 보안 강도입니다. 표준과 체크리스트가 요구하는 값은 다음과 같습니다.

- **RFC 7518 3.2절**: HMAC-SHA-2 계열은 해시 출력과 같거나 더 큰 키를 써야 합니다(MUST). HS256은 256비트(32바이트), HS384는 384비트, HS512는 512비트 이상입니다.
- **RFC 7515 3.3절**: RS256·RS384·RS512는 2048비트 이상의 RSA 키를 써야 합니다(MUST).
- **RFC 8725 3.5절**: 사람이 외우기 쉬운 비밀번호를 keyed-MAC 키로 직접 쓰면 안 됩니다(MUST NOT).
- **OWASP JWT Cheat Sheet**: 시크릿은 로컬의 암호학적으로 안전한 난수 생성기로 만들어야 하고, 출력 크기 이상이어야 하며, 최소 160비트의 엔트로피가 있어야 합니다. 비밀번호나 하드코딩된 시크릿은 안 된다고 예시까지 들고 있습니다.

왜 이렇게까지 강조할까요. HMAC 검증에는 시크릿이 필요하고, 공격자는 토큰을 하나만 확보하면 오프라인에서 "추측한 시크릿으로 HMAC을 계산해 시그니처와 비교"하는 사전 공격을 무제한으로 돌릴 수 있습니다. `secret`, `password`, `changeme`, 회사명, 서비스명, 연도 붙은 문자열, 짧은 Base64 문자열은 대부분 즉시 뚫립니다. 약한 시크릿이 뚫리면 그 키로 서명되는 모든 토큰을 위조할 수 있으므로 영향 범위가 곧 서비스 전체입니다.

### 4.2 흔한 약한 시크릿 패턴

| 패턴 | 왜 위험한가 | 안전한 대안 |
|---|---|---|
| `secret`, `my-secret`, `jwt-secret-key` 같은 사전 단어 | 사전 공격으로 수초~수분 내 추측 | 32바이트 이상 CSPRNG 난수 바이트 |
| `SpringBoot2027`, 회사명·서비스명 조합 | 사람이 만든 패턴은 마스킹 규칙으로 대부분 생성 가능 | `Jwts.SIG.HS256.key().build()` 같은 라이브러리 키 생성기 |
| 코드·설정 파일에 하드코딩된 시크릿 | 저장소 열람, 이미지 레이어, 로그로 유출 | 시크릿 매니저·환경 변수 주입, 저장소 스캔 |
| 16바이트(128비트) 시크릿을 HS256에 사용 | RFC 7518 3.2절 위반. 보안 강도가 128비트로 떨어짐 | HS256은 32바이트 이상, HS512는 64바이트 이상 |
| Base64 문자열을 디코딩 없이 그대로 키로 사용 | 엔트로피 계산이 흐려지고 길이 검증이 어긋남 | 원시 바이트로 디코딩해 길이를 검사 |
| 운영·개발·스테이징이 같은 시크릿 공유 | 한 환경의 유출이 전 환경으로 확산 | 환경별 별도 키, 별도 `kid` |
| 모든 서비스·모든 `aud`가 같은 시크릿 공유 | 한 수신자가 다른 수신자용 토큰을 위조 가능 | (issuer, audience) 쌍마다 별도 키 |

jjwt를 쓰면 `Keys.hmacShaKeyFor(bytes)`가 HS256은 32바이트, HS384는 48바이트, HS512는 64바이트 미만을 `WeakKeyException`으로 거부합니다. 이 예외를 테스트 환경에서만 통과시키려고 키 길이를 억지로 줄이지 말고, 키를 제대로 생성하는 쪽으로 고쳐야 합니다. Nimbus도 `SecretKey`의 길이와 알고리즘이 맞지 않으면 서명 검증에서 실패하지만, 라이브러리가 길이를 검사해 준다고 해서 낮은 엔트로피(추측 가능한 문자열 32바이트)까지 걸러 주지는 않습니다. 길이 검사는 최소선이고, 엔트로피는 별개입니다.

```bash
# 운영에서 HS256용 256비트 키를 만들 때의 예
openssl rand -base64 32
```

```java
// 생성한 키를 그대로 코드에 넣지 말고 시크릿 매니저에서 읽어 SecretKey로 변환한다
byte[] keyBytes = Base64.getDecoder().decode(secretManager.get("jwt/hs256/current"));
SecretKey key = Keys.hmacShaKeyFor(keyBytes); // 32바이트 미만이면 WeakKeyException
```

### 4.3 키 재사용과 교차 JWT 혼동

키가 충분히 강해도 재사용하면 약해집니다. OWASP JWT Cheat Sheet는 MAC 키에 대해 "(issuer, audience) 쌍마다 다른 시크릿을 써야 하고, 같은 시크릿을 여러 수신자와 공유하면 한 수신자가 발급자를 사칭해 토큰을 위조할 수 있다"고 경고합니다. 비대칭 키도 마찬가지로 `use`를 섞지 말 것(서명 키를 암호화에 재사용하지 말 것)을 권고합니다.

또 하나의 단골 사고는 **교차 JWT 혼동(cross-JWT confusion)** 입니다. 예를 들어 같은 발급자가 OIDC ID Token과 API Access Token을 같은 키로 서명하고 클레임 구조도 비슷하면, 공격자는 클라이언트에게 발급된 ID Token을 API에 그대로 제시해 인증을 통과시키려 합니다. RFC 8725 3.11절은 `typ` 헤더로 명시적 타입을 붙이고(RFC 9068 OAuth 2.0 Access Token 프로파일은 `at+jwt`를 사용), 3.12절은 서로 다른 종류의 JWT에 상호 배타적인 검증 규칙(다른 키, 다른 필수 클레임, 다른 `aud`, 다른 `iss`, 다른 `typ`)을 적용하라고 요구합니다.

OIDC의 ID Token과 액세스 토큰을 나눠 쓰는 구조는 [백엔드 3편 OAuth 2.0 & OIDC](https://find-marshmello.tistory.com/293)에서도 다뤘는데, 그 글의 "ID Token의 서명과 `aud`를 검증해야 한다"는 원칙이 여기서는 "같은 키로 서명된 다른 종류 토큰을 어떻게 구분할 것인가"로 이어집니다. Spring Security 7.2.1의 기본 검증기 `JwtValidators.createDefault()`는 `JwtTypeValidator.jwt()`를 포함합니다. 이 검증기는 `typ` 헤더가 `JWT`이거나 아예 없을 때만 통과시키고, `at+jwt` 같은 다른 타입은 거부합니다. 즉 API가 RFC 9068 액세스 토큰(`typ: at+jwt`)을 받는 서비스라면 기본값 그대로는 정상 토큰이 거부되므로, 타입 검증기를 명시적으로 바꿔야 합니다. 반대로 OIDC ID Token만 받는 서비스라면 기본값이 `JWT` 또는 빈 `typ`을 허용하므로, 액세스 토큰과 구분하려면 별도 검증기가 필요합니다.

```java
String issuer = "https://auth.example.com";
String audience = "https://api.example.com";

NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSetUri(jwksUri)
        .jwsAlgorithms(algorithms -> algorithms.add(SignatureAlgorithm.RS256))
        .build();

// at+jwt 액세스 토큰만 받는 API: JwtTypeValidator를 직접 넣으면 기본 JWT 검증기는 추가되지 않는다
decoder.setJwtValidator(JwtValidators.createDefaultWithValidators(List.of(
        new JwtTypeValidator("at+jwt"),
        new JwtIssuerValidator(issuer),
        new JwtClaimValidator<List<String>>(JwtClaimNames.AUD,
                aud -> aud != null && aud.contains(audience))
)));
```

위 코드에서 `JwtValidators.createDefaultWithValidators`는 넘긴 목록에 `JwtTypeValidator`가 이미 있으면 기본 `JwtTypeValidator.jwt()`를 추가하지 않고, 없는 것만(타임스탬프 검증, X.509 인증서 지문 검증) 채워 넣습니다. 이 동작은 Spring Security 7.2.1 소스에서 확인했습니다.

### 4.4 시크릿 저장과 회전 점검

HS256을 계속 쓸 거라면 키를 "비밀번호"가 아니라 "버전이 있는 자격 증명"으로 다뤄야 합니다.

- **저장 위치**: 코드·저장소·컨테이너 이미지에 넣지 않고 시크릿 매니저나 주입된 환경 변수로만 전달합니다. 빌드 로그와 힙 덤프, 액추에이터 엔드포인트로도 시크릿이 새지 않는지 확인합니다([Spring Boot Actuator 노출 점검](https://find-marshmello.tistory.com/315)).
- **버전과 `kid`**: 시크릿을 교체할 때 새 키에 새 `kid`를 붙이고, 검증기는 이전 키와 새 키를 잠시 함께 받아들여야 무중단 회전이 됩니다.
- **회전 주기**: 정기 회전과 사고 대응 회전을 나눕니다. 유출이 의심되면 정기 일정을 기다리지 않고 즉시 새 키로 바꾸고, 이전 키로 발급된 토큰은 만료를 기다리지 말고 폐기 정책(짧은 수명, `jti` 거부 목록, 세션 무효화)으로 끊습니다.
- **토큰 수명**: 액세스 토큰 수명을 짧게 두면 키 유출·탈취 시 피해 창이 줄어듭니다. `exp`를 반드시 요구하는지도 함께 봅니다(6장에서 다시 다룹니다).

| 점검 항목 | 확인 방법 | 통과 기준 |
|---|---|---|
| HS256 키 길이 | 키 생성 코드, 시크릿 매니저 값의 바이트 수 | 32바이트 이상(HS512는 64바이트) |
| 키 엔트로피 | 비밀번호·사전 단어·하드코딩 여부 검색 | CSPRNG 생성, 저장소에 문자열 없음 |
| 키 분리 | 발급자·수신자·토큰 종류별 키 목록 | (issuer, audience, token type)마다 별도 키 |
| 회전 준비 | 이전 키와 새 키의 `kid`가 JWKS에 공존하는지 | 새 키로 서명 전에 공개키가 먼저 게시됨 |
| 사고 대응 | 유출 시 폐기 절차 문서와 담당 | 키 폐기·토큰 무효화·재발급 절차 존재 |
---

## 5. JWKS와 kid: 키 선택과 회전에서 생기는 실패

### 5.1 JWK Set과 kid의 표준 동작

RFC 7517 5절은 JWK Set을 `"keys"` 멤버를 갖는 JSON 객체로 정의하며, `keys` 값은 JWK 배열입니다. 같은 절은 JWK Set 안의 멤버 이름이 중복되면 안 되고, 파서는 중복 이름이 있는 JWK Set을 거부하거나 JSON 파서의 "마지막 값 우선" 규칙을 쓰는 파서여야 한다고 적습니다. 또한 구현은 이해하지 못하는 `kty`나 필수 멤버가 빠진 JWK는 무시하는 것이 좋다고(SHOULD) 합니다.

키를 고르는 데 쓰는 `kid`는 RFC 7517 4.5절에서 "JWK Set 안에서 특정 키를 골라내는 값"으로 정의됩니다. 키 롤오버 때 어떤 키인지 가리키는 용도이고, JWK Set 안의 서로 다른 키는 서로 다른 `kid`를 쓰는 것이 좋습니다(SHOULD). `kid`는 대소문자를 구분하는 문자열이고, JWK Set 쪽 JWK의 `kid`와 토큰 헤더의 `kid`(RFC 7515 4.1.4절)를 맞춰 찾습니다. 토큰 헤더의 `kid`는 어디까지나 "힌트"이며, 구조는 표준이 정하지 않습니다.

Nimbus JOSE+JWT가 실제로 키를 고르는 흐름은 소스에서 이렇게 확인됩니다.

1. `JWSVerificationKeySelector.selectJWSKeys`가 헤더의 `alg`가 허용 집합에 없으면 바로 빈 후보 목록을 돌려줍니다.
2. `JWKMatcher.forJWSHeader`가 알고리즘에서 기대되는 `kty`(RSA·EC·oct 등), 헤더의 `kid`, `use`(서명 키 또는 `use` 미지정), `alg`(JWK에 값이 있으면 같은 값, 없으면 통과), `x5t#S256` 지문으로 JWK Set을 필터링합니다.
3. 후보가 하나도 없으면 `JWKSetBasedJWKSource.get`이 JWK Set을 한 번 더 받아와 다시 매칭합니다. 모르는 `kid`일 때 재조회가 일어나는 지점이 여기입니다.
4. `DefaultJWTProcessor`는 후보 키를 순서대로 시도해 서명이 맞는 키를 찾고, 마지막 후보까지 실패하면 `BadJWSException("Signed JWT rejected: Invalid signature")`로 거부합니다.

여기서 실무적으로 중요한 함의가 두 가지 있습니다. 첫째, 토큰에 `kid`가 없으면 `kid` 조건이 비어 모든 후보 키가 매칭되므로 JWKS에 서명 키가 여러 개인 순간 "아무 키나 순서대로 시도"하게 됩니다. 맞는 키를 결국 찾더라도 검증 비용이 늘고, 회전 중에는 어떤 키로 서명됐는지 추적할 수 없습니다. 둘째, `kid`가 있어도 JWK에 `alg`가 비어 있으면 키 타입 계열의 알고리즘과 모두 매칭됩니다. 그래서 토큰에는 항상 `kid`를 넣고, JWKS의 키에는 `kid`와 `alg`, `use: sig`를 명시하는 것이 좋습니다.

| JWK 필드 | 검증에서의 의미 | 흔한 실수 |
|---|---|---|
| `kty` | 키 타입(RSA, EC, oct 등). 알고리즘에 맞는 타입만 매칭 | 서명 키와 암호화 키를 같은 JWK Set에 섞어 두고 구분하지 않음 |
| `use` | `sig`(서명) 또는 `enc`(암호화) | `enc` 공개키가 서명 검증에 매칭될 여지를 남김 |
| `key_ops` | 허용된 키 연산 목록 | `verify`가 아닌 키가 들어와도 걸러지지 않음 |
| `alg` | 이 키에 의도된 알고리즘 | 비워 두면 같은 키 타입 계열 전체 알고리즘과 매칭 |
| `kid` | 키 롤오버 시 특정 키를 지정 | 회전 때 재사용하거나 모든 키에 같은 값 부여 |
| `x5c`, `x5t#S256` | X.509 인증서 체인·지문 | 토큰의 `x5c` 헤더를 검증 없이 신뢰 |

토큰에 넣을 `kid` 값은 RFC 7638(JWK Thumbprint) 방식으로 공개키에서 계산한 지문을 쓰는 방법이 흔합니다. 키 내용에서 결정적으로 계산되므로 다른 키와 충돌하기 어렵고, 키를 새로 만들 때마다 새 값을 자동으로 얻습니다. JWKS 예시는 다음과 같은 모양입니다.

```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "2026-key-a",
      "n": "0vx7agoebGcQSuuPiLJXZptN9nndrQmbXEps2ai...",
      "e": "AQAB"
    },
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "2027-key-b",
      "n": "sXchDaQebVhSWuPiLJXZptN9nndrQmbXEps2ai...",
      "e": "AQAB"
    }
  ]
}
```

### 5.2 헤더의 jku·jwk·x5u를 신뢰하지 않는다

RFC 7515 6절은 JWS의 키를 식별하는 헤더로 `jku`, `jwk`, `kid`, `x5u`, `x5c`, `x5t`, `x5t#S256`을 나열합니다. 문제는 이 값들이 전부 공격자가 보낼 수 있는 입력이라는 점입니다. RFC 8725 3.10절은 "`kid`는 조회에 쓰이므로 SQL·LDAP 주입이 없도록 검증·정제하라"고 하고, "`jku`(JWK Set URL)나 `x5u`(X.509 URL)를 무조건 따라가면 SSRF가 될 수 있으므로 허용 목록과 쿠키 미전송 같은 보호를 적용하라"고 경고합니다.

CVE-2018-0114는 이 문제가 실제로 터진 사례입니다. Cisco `node-jose` 0.11.0 미만은 JWS 헤더에 공격자가 넣은 공개키(`jwk`)를 검증에 신뢰했습니다. 공격자는 원래 서명을 지우고 자기 공개키를 헤더에 넣은 뒤 그에 맞는 자기 개인키로 서명해 토큰을 통과시킬 수 있었습니다.

OWASP JWT Cheat Sheet는 원칙을 이렇게 정리합니다. `jwk`, `jku`, `x5u`, `x5c`는 토큰이 검증 키를 "가리키는" 값이지 신뢰의 근원이 아니며, 검증 키는 발급자와 미리 약속한 `jwks_uri`나 고정한 키처럼 out-of-band로 정한 신뢰 저장소에서만 가져와야 합니다. `kid`, `x5t`, `x5t#S256`은 이미 신뢰하는 JWKS 안에서 어느 키를 쓸지 고르는 용도로만 씁니다.

Nimbus의 `JWSVerificationKeySelector`는 설정된 `JWKSource`(우리가 지정한 JWKS URL)와 `kid`·`x5t#S256`만 사용하고, `JWKMatcher.forJWSHeader`가 `jku`·`jwk`·`x5u`를 읽지 않습니다. 즉 이 경로를 쓰는 한 토큰 헤더가 키 조회 URL을 바꾸지 못합니다. 반대로 다음 같은 코드는 만들면 안 됩니다.

```java
// 절대 하지 말 것: 토큰 헤더의 jku URL을 그대로 받아 JWKS를 가져오는 코드
String jku = jwsHeader.getJWKURL().toString();
JWKSet set = JWKSet.load(new URL(jku)); // SSRF + 공격자 키 수용
```

`kid`를 직접 조회에 쓰는 구조라면(예: 키 저장소에서 `SELECT ... WHERE kid = ?` 또는 파일 이름으로 사용) 길이와 문자 집합을 제한하고 파라미터 바인딩을 씁니다. 예를 들어 `[A-Za-z0-9._-]{1,128}` 패턴을 벗어나거나, 신뢰하는 JWKS에서 `kid`가 일치하는 키를 찾지 못하면 즉시 거부합니다. `kid`를 로그에 남길 때도 줄바꿈과 제어 문자를 제거합니다.

### 5.3 JWKS 캐시와 모르는 kid: 기본값을 알고 있어야 한다

JWKS는 모든 요청마다 원격에서 받아 오면 안 되므로 라이브러리는 캐시를 둡니다. 문제는 캐시의 TTL과 "모르는 kid가 왔을 때의 재조회"가 서로 맞물려 장애와 공격 표면을 만든다는 점입니다.

Spring Security 7.2.1과 Spring Boot 4.2.1, Nimbus 소스에서 확인한 기본 동작은 다음과 같습니다.

| 항목 | Spring Security 7.2.1 `NimbusJwtDecoder` | Nimbus `JWKSourceBuilder` 기본값 | 운영 팁 |
|---|---|---|---|
| JWKS 캐시 TTL | 문서 기준 기본 5분(메모리 캐시). `Cache` 빈을 주면 그 캐시 사용 | `DEFAULT_CACHE_TIME_TO_LIVE` 5분 | 짧은 접속 토큰 수명보다 길지 않게 조정. 여러 인스턴스는 공유 캐시 검토 |
| 캐시 갱신 대기 | Nimbus `cacheRefreshTimeout` 사용 | `DEFAULT_CACHE_REFRESH_TIMEOUT` 15초 | 갱신 중 다른 스레드는 이 시간만큼 대기 후 실패 |
| 선행 갱신(refresh ahead) | `refreshAheadCache(false)`로 끔 | 기본 켜짐, `DEFAULT_REFRESH_AHEAD_TIME` 30초 | 끈 상태면 TTL 만료 시점에 첫 요청이 갱신 비용을 냄 |
| 재조회 제한(rate limit) | `rateLimited(false)`로 끔 | 기본 켜짐, 최소 간격 30초에 기간당 2회 허용 | 끈 상태면 모르는 `kid`마다 JWKS 재조회가 일어날 수 있음 |
| 모르는 kid 처리 | `JWKSetBasedJWKSource`가 캐시를 다시 받아와 재매칭 | 동일 | 무작위 `kid` 대량 전송 시 JWKS 엔드포인트 부하와 응답 지연 증가 |

여기서 `NimbusJwtDecoder.withJwkSetUri(...)`가 Nimbus의 `JWKSourceBuilder`를 만들 때 `.refreshAheadCache(false).rateLimited(false).cache(this.cache instanceof NoOpCache)`를 호출한다는 점이 특히 중요합니다. 기본 상태(`NoOpCache`)에서는 Nimbus 내부 캐시가 켜져 5분 TTL로 동작하지만, 선행 갱신과 재조회 제한은 꺼져 있습니다. 즉 공격자가 `kid`를 매번 다르게 넣은 토큰을 보내면, 검증기는 캐시에서 키를 못 찾고 매 요청마다 JWKS를 다시 받아오게 됩니다. JWKS 엔드포인트가 느리거나 외부에 있으면 이 자체가 지연 증폭과 가용성 공격이 됩니다.

대응은 세 가지 방향이 있습니다.

- **재조회 제한 켜기**: Spring Security 7.0부터 `NimbusJwtDecoder.withJwkSource(...)`가 있으므로, 허용 알고리즘을 고정한 `JWSVerificationKeySelector`와 `JWKSourceBuilder`로 만든 `JWKSource`를 넘기고 `.rateLimited(30 * 1000L)` 같은 간격을 둘 수 있습니다. Nimbus를 직접 쓴다면 기본값(30초에 2회)이 그대로 적용됩니다.
- **공유 캐시와 앞단 보호**: 여러 인스턴스가 각자 JWKS를 받아 오지 않도록 Spring `Cache`(예: 공유 캐시 매니저)를 주고, JWKS 엔드포인트 호출 수를 모니터링합니다. 이때 커스텀 `Cache`를 넘기면 Nimbus 내부 재조회 제한이 꺼지므로 앞단이나 호출부에서 빈도를 제한해야 합니다.
- **관찰과 경보**: "모르는 kid"와 "JWKS 조회 실패"를 지표로 남기고, 정상 시간대보다 급증하면 경보를 띄웁니다. 원인은 공격일 수도 있고, 키 회전 순서가 잘못되어 정상 클라이언트가 새 `kid`를 먼저 보낸 것일 수도 있습니다.

Nimbus의 `RemoteJWKSet`을 직접 쓸 때의 기본 HTTP 제한도 알아 둘 만합니다. 소스에 정의된 기본값은 연결 타임아웃 500ms, 읽기 타임아웃 500ms, 응답 크기 한도 50KB입니다. JWKS 엔드포인트가 이 시간 안에 응답하지 못하면 검증이 실패하므로, 네트워크 지연이 큰 환경에서는 타임아웃을 조정하고 실패 시 이전 캐시를 유지하는 전략(예: `OutageTolerantJWKSetSource`)을 검토합니다.

### 5.4 무중단 키 회전 절차

키 회전이 인증 장애로 이어지는 이유는 대부분 "발급기에서 새 키로 서명을 시작했는데 검증기 캐시에는 아직 새 공개키가 없다" 또는 "검증기는 새 키로 바꿨는데 아직 유효한 기존 토큰의 서명 키를 JWKS에서 먼저 지웠다"입니다. 순서를 정하면 다음과 같습니다.

1. **새 키를 만들고 `kid`를 정합니다.** RSA는 2048비트 이상(RS256은 RFC 7518 3.3절 요구사항)을 쓰고, ECDSA는 OWASP 최신 치트시트가 `ES256`(P-256)을 더 이상 권장하지 않고 `ES384`를 우선하므로 새 키라면 `ES384` 이상을 검토합니다. `kid`는 키마다 새로 만들고, RFC 7638 지문처럼 겹치지 않는 값을 씁니다. 이전 키의 `kid`를 재사용하지 않습니다.
2. **JWKS에 새 공개키를 먼저 추가합니다.** 기존 키는 그대로 둡니다. JWKS 응답에 새 `kid`가 보이는지, HTTPS로만 제공되는지, `Cache-Control`이 검증기 캐시 정책과 맞는지 확인합니다.
3. **검증기 캐시가 새 키를 보게 될 때까지 기다립니다.** 기준은 "가장 긴 검증기 캐시 TTL + 배포·재시작에 걸리는 시간"입니다. Spring 기본 5분 캐시라면 최소 5분, 여유를 둬 10~15분을 기다립니다. 공유 캐시를 1시간 TTL로 쓴다면 1시간을 기다려야 합니다.
4. **발급기가 새 `kid`로 서명을 시작합니다.** 이 시점부터 새로 발급되는 토큰은 새 키로 서명됩니다. 모니터링에서 새 `kid` 토큰의 검증 실패율이 0에 가까운지 확인합니다.
5. **기존 키는 토큰 최대 수명 + 클록 스큐가 지날 때까지 JWKS에 남깁니다.** 예를 들어 액세스 토큰 수명이 1시간이고 스큐가 60초라면, 서명 전환 후 최소 61분은 기존 키를 유지해야 아직 유효한 기존 토큰이 거부되지 않습니다.
6. **기존 키 사용량이 0이 된 뒤 JWKS에서 제거합니다.** 로그와 지표에서 이전 `kid` 토큰 수가 0인지 확인한 후 제거합니다. 제거 시점에도 JWKS 캐시 TTL만큼의 전파 지연이 있습니다.

> 회전의 기본 순서는 "공개키는 먼저, 서명 전환은 나중, 기존 키 제거는 마지막"입니다. 이 순서를 지키면 정상 사용자는 새 키와 옛 키를 모두 검증받으며 무중단으로 전환됩니다.

사고 대응 회전은 순서가 다릅니다. 키 유출이 확인되면 2~6단계를 기다리지 않고 손상된 키를 JWKS에서 즉시 제거하고, 발급기를 새 키로 바꾸며, 손상 키로 서명된 토큰은 만료를 기다리지 말고 폐기(세션 무효화, `jti` 거부 목록, 키 버전 클레임 거부)합니다. 이때 정상 사용자의 일부 요청이 401이 되는 것은 의도된 결과이며, 재로그인으로 새 토큰을 받게 합니다.

| 회전 실수 | 결과 | 예방 |
|---|---|---|
| 발급기를 먼저 바꾸고 JWKS에 새 키를 나중에 게시 | 정상 사용자 전원이 모르는 `kid`로 401 | JWKS에 새 키를 먼저 게시하고 캐시 TTL 이상 대기 |
| 기존 키를 토큰 수명보다 일찍 제거 | 아직 유효한 토큰이 401 | 최대 수명 + 클록 스큐까지 기존 키 유지 |
| 검증기 캐시보다 짧게 기다림 | 인스턴스마다 다른 키셋으로 성공·실패가 갈림 | 최대 캐시 TTL + 배포 시간만큼 대기 |
| `kid`를 새 키에 재사용 | 검증기가 옛 키로 검증해 실패, 추적 불가 | 키마다 새 `kid` 발급 |
| JWKS 응답에 긴 `Cache-Control` 또는 CDN 캐시 | 새 키가 오래 노출되지 않음 | JWKS 캐시 헤더와 무효화 절차 점검 |
| 회전과 동시에 알고리즘도 바꿈 | 알고리즘 허용 목록과 키가 함께 어긋나 장애 원인 분리 어려움 | 키 회전과 알고리즘 변경을 별도 배포로 분리 |

### 5.5 회전과 검증을 관찰한다

회전이 잘 됐는지 확인하려면 "401이 늘었다" 정도의 로그가 아니라 이유별 지표가 필요합니다. 검증 실패를 `unsupported_alg`, `unknown_kid`, `signature_invalid`, `expired`, `not_yet_valid`, `bad_issuer`, `bad_audience`, `bad_type`처럼 코드로 나눠 세고, JWKS 조회 횟수·실패율·마지막 성공 시각을 기록합니다. 회전 중에는 `kid`별 검증 성공·실패 수를 대시보드에 두어 새 키와 이전 키의 전환을 확인합니다.

로그에 토큰 원문을 남기면 안 됩니다. JWT는 그 자체가 베어러 자격 증명이므로 액세스 로그·에러 로그·APM trace에 Authorization 헤더를 남기면 로그 열람 권한이 있는 사람이 곧 토큰을 가진 사람이 됩니다. 대신 `iss`, `aud`, `kid`, `jti`, 만료 시각, 실패 이유 코드만 남깁니다.

배포 파이프라인에는 회전 리허설을 음성·양성 테스트로 넣습니다. 새 키로 서명한 토큰이 통과하는지, 이전 키로 서명한 토큰이 유효 기간까지 통과하는지, 모르는 `kid` 토큰이 401이면서 JWKS 조회가 제한되는지를 확인합니다.

---

## 6. 클레임과 헤더 검증의 나머지 구멍

서명과 키가 안전해도 클레임 검증이 비어 있으면 토큰은 다른 서비스에서 재사용되거나 만료 뒤에도 통합니다. RFC 7519가 `exp`, `nbf`, `iss`, `aud`, `sub`, `jti`를 모두 "선택(OPTIONAL)"으로 둔 까닭에, 라이브러리 기본값만 믿으면 서비스에 필요한 요구사항이 빠질 수 있습니다.

### 6.1 exp와 nbf: "있으면 검사"와 "항상 요구"는 다르다

RFC 7519 4.1.4절은 `exp`가 있으면 현재 시각이 그 시각보다 반드시 이전이어야 하고, 시계 오차를 위해 몇 분 정도의 여유(leeway)를 둘 수 있다고 합니다. 4.1.5절의 `nbf`도 비슷합니다. 둘 다 값이 있어야만 검사 대상이 됩니다.

Spring Security 7.2.1의 `JwtTimestampValidator`는 기본 클록 스큐가 60초이고, 7.0에서 추가된 `setAllowEmptyExpiryClaim`·`setAllowEmptyNotBeforeClaim`의 기본값이 둘 다 `true`입니다. 즉 `exp`가 없는 토큰도 기본 검증기를 그대로 통과합니다. 토큰 수명을 강제하려면 옵션을 끄거나 별도 검증기를 붙여야 합니다.

```java
// Spring Security 7.2.1: exp 없는 토큰을 거부하도록 타임스탬프 검증기 설정
JwtTimestampValidator timestampValidator = new JwtTimestampValidator(Duration.ofSeconds(60));
timestampValidator.setAllowEmptyExpiryClaim(false); // exp 필수
timestampValidator.setAllowEmptyNotBeforeClaim(false); // nbf도 필수로 할 경우
```

jjwt는 `JwtParserBuilder`에서 `requireIssuer`·`requireAudience` 같은 메서드로 필수 클레임을 요구할 수 있고, 클레임 누락·불일치는 파싱 단계에서 예외로 거부됩니다. 어떤 라이브러리를 쓰든 "`exp`가 없는 토큰이 401인가"는 반드시 음성 테스트로 확인해야 합니다.

### 6.2 iss와 aud: 키와 발급자, 수신자를 묶는다

**발급자(`iss`) 검증**은 단순한 문자열 비교가 아니라 "서명에 쓴 키가 그 발급자의 것인가"를 묶는 작업입니다(RFC 8725 3.8절). Spring Boot 4.2.1 소스를 보면 `JwtIssuerValidator`는 `issuer-uri` 속성이 설정된 경우에만 추가됩니다. `jwk-set-uri`만 주고 `issuer-uri`를 비워 두면 기본 검증기는 `typ`, `exp`/`nbf`, X.509 지문만 확인하고 `iss`는 검사하지 않습니다. `issuer-uri`를 설정하면 부팅 시 발급자 메타데이터를 조회해 메타데이터의 `issuer` 값이 설정값과 같은지 확인하고, JWKS URL도 그 메타데이터에서 가져옵니다.

**대상(`aud`) 검증**은 Spring Boot의 `spring.security.oauth2.resourceserver.jwt.audiences`를 설정했을 때만 추가됩니다. 소스의 `audienceValidator`는 토큰의 `aud` 클레임(배열)과 설정한 수신자 목록에 교집합이 있어야 통과합니다. 이 속성이 비어 있으면 같은 발급자가 여러 서비스에 토큰을 발급하는 환경에서, A 서비스용 토큰을 B 서비스에 제시해도 통과할 수 있습니다(RFC 8725 3.9절의 치환 공격).

발급자 혼동(issuer confusion)도 함께 봐야 합니다. 여러 발급자를 신뢰하는 검증기가 `kid`만으로 "신뢰하는 발급자들의 JWKS 합집합"에서 키를 찾으면, 공격자는 자기 발급자 B의 키에 맞는 `kid`를 넣고 `iss`는 A로 적은 토큰을 만들어 통과시킬 수 있습니다. OWASP Cheat Sheet는 "발급자별로 그 발급자의 `jwks_uri`에서만 키를 고르고, 여러 발급자 키를 합쳐 검색하지 말 것"을 방어 원칙으로 제시합니다.

```yaml
# Spring Boot 4.2.1: 발급자·대상·알고리즘을 모두 명시하는 예
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
          jwk-set-uri: https://auth.example.com/.well-known/jwks.json
          jws-algorithms: RS256
          audiences: https://api.example.com
```

### 6.3 typ, crit, 중복 헤더: 파싱 단계의 작은 구멍

- **`typ` 헤더**: RFC 8725 3.11절은 다른 종류의 JWT와 혼동될 수 있는 토큰에 명시적 타입(`typ`)을 붙이고 검증기가 그 값을 확인하라고 권고합니다. Spring Security 7.2.1의 기본 `JwtTypeValidator.jwt()`는 `typ`가 `JWT`이거나 비어 있을 때만 통과시키므로, `at+jwt`(RFC 9068) 같은 값을 쓰는 API는 4.3절처럼 검증기를 직접 넣어야 합니다. Nimbus `DefaultJOSEObjectTypeVerifier`도 기대 타입과 대안 타입을 지정해 같은 역할을 합니다.
- **`crit` 헤더**: RFC 7515 4.1.11절은 `crit`에 나열된 확장 헤더를 수신자가 모두 이해하고 처리해야 하며, 하나라도 이해하지 못하면 토큰을 거부해야 합니다. jjwt 0.13.0은 `JwtParserBuilder.critical()`로 지원한다고 선언하지 않은 `crit` 파라미터가 있으면 `UnsupportedJwtException`으로 거부하고, 서명되지 않은 `none` 토큰에 `crit`가 있으면 `MalformedJwtException`으로 거부합니다. 페이로드 인코딩을 끄는 `b64`(RFC 7797) 확장도 명시적으로 켤 때만 허용합니다.
- **중복 헤더 파라미터**: RFC 7515 5.2절 4단계는 JOSE 헤더에 중복된 헤더 이름이 없는지 확인하도록 요구합니다. JSON 파서에 따라 중복 키를 먼저 값으로 읽거나 마지막 값으로 읽으면, 게이트웨이와 애플리케이션이 서로 다른 `alg`나 `kid`를 보게 되는 파서 불일치가 생깁니다. 사용 중인 스택이 `{"alg":"RS256","alg":"none"}` 같은 토큰을 거부하는지 테스트해 둬야 합니다.
- **`sub` 조회**: RFC 8725 3.8절은 `sub`이 유효한 주체인지, `(iss, sub)` 쌍이 애플리케이션의 신뢰 범위에 있는지 확인하라고 합니다. `sub`을 그대로 SQL·파일 경로·캐시 키에 넣으면 주입 위험이 생기므로, `iss`와 함께 묶어 내부 사용자 ID로 매핑하는 편이 안전합니다.

| 클레임·헤더 | 표준 요구 | Spring Boot 4.2.1·Spring Security 7.2.1 기본 | jjwt 0.13.0 기본 | 운영 권장 |
|---|---|---|---|---|
| `exp` | 있으면 현재 시각 이전이어야 함. 선택 클레임 | `JwtTimestampValidator` 기본 60초 스큐, 빈 `exp` 허용 | 만료 검증, 빈 `exp`는 정책에 따라 다름 | `exp` 필수로 설정하고 스큐 60초 이하 |
| `nbf` | 있으면 현재 시각 이후여야 함 | 빈 `nbf` 허용 | 있으면 검증 | 필요할 때만 발급, 빈 값 정책 명시 |
| `iss` | 키와 발급자 결합 확인 | `issuer-uri` 설정 시에만 검증 | `requireIssuer` 명시 시 | 항상 검증, 발급자별 JWKS 분리 |
| `aud` | 다수 수신자면 필수 검증 | `audiences` 설정 시에만 검증 | `requireAudience` 명시 시 | 항상 검증, 서비스별 `aud` 값 고정 |
| `typ` | 명시 타입 권고 | `JWT` 또는 빈 값 허용 | 헤더 타입 검증 없음(필요 시 커스텀) | `at+jwt` 등 명시 타입 요구 |
| `crit` | 미지원 파라미터면 거부 | Nimbus 타입 검증기와 별개로 동작 | 선언하지 않은 `crit` 거부 | 기본 거부 유지, 필요한 확장만 선언 |
| 중복 헤더 | 거부해야 함 | 라이브러리·파서 동작 확인 필요 | 동작 확인 필요 | 중복 `alg`·`kid` 토큰 음성 테스트 |

---

## 7. 점검 체크리스트와 진단 절차

### 7.1 코드·설정 점검 체크리스트

아래 표는 앞선 장의 내용을 실무 점검 순서로 재배열한 것입니다. 각 항목은 "코드를 읽어 확인"하거나 "토큰을 만들어 401을 확인"하는 식으로 검증 결과를 남길 수 있어야 합니다.

| 영역 | 확인할 것 | 확인 방법 | 통과 기준 |
|---|---|---|---|
| 알고리즘 | 허용 알고리즘을 애플리케이션이 고정했는가 | `jws-algorithms`, `JWSVerificationKeySelector` 집합, jjwt `verifyWith` 확인 | `alg` 허용 목록 외 토큰 401 |
| `none` | `alg=none` 토큰이 거부되는가 | 서명 부분이 빈 토큰으로 요청 | 모든 보호 경로 401 |
| 라이브러리 | 오래된 JWT 라이브러리·JDK가 없는가 | 의존성 버전, CVE 조회, JDK 패치 | 알려진 CVE 미해당, JDK 최신 패치 |
| 키 타입 | 공개키가 HS256 시크릿으로 해석될 여지가 없는가 | HS256으로 공개키 PEM 서명한 토큰 테스트 | 401 |
| HS 시크릿 | 32바이트 이상 CSPRNG인가 | 키 생성 코드·시크릿 값 길이·패턴 점검 | 길이 충족, 사전 단어·하드코딩 없음 |
| 키 분리 | 용도·수신자·환경별 키가 나뉘었는가 | 키 목록과 `kid` 매핑표 | 교차 사용 없음 |
| JWKS | 신뢰하는 JWKS에서만 키를 고르는가 | `jku`·`jwk`·`x5u` 처리 코드 확인 | 헤더 URL·내장 키 무시 |
| `kid` | `kid`를 조회에 쓸 때 주입이 없는가 | 조회 코드, 패턴 검증 | 파라미터 바인딩·패턴 제한 |
| 클레임 | `exp`·`iss`·`aud`·`typ`을 검증하는가 | 설정·검증기 빈 확인, 위조 클레임 테스트 | 각 불일치 토큰 401 |
| 캐시 | JWKS TTL과 재조회 제한이 적절한가 | 캐시 설정·`rateLimited`·모니터링 | 무작위 `kid` 폭주 시 재조회 제한 |
| 회전 | 회전 순서와 문서가 있는가 | 회전 절차·리허설 결과 | 무중단 회전 리허설 통과 |
| 로그 | 토큰 원문을 남기지 않는가 | 로그 설정·APM 설정 | Authorization 헤더·토큰 본문 미기록 |

### 7.2 음성 테스트 목록

배포 전후에 아래 토큰을 만들어 모두 401이 나오는지 자동화 테스트로 고정해 두면 회귀를 빨리 잡습니다. 토큰은 테스트용 키로 직접 만들고, 운영 키는 쓰지 않습니다.

1. `alg`를 `none`으로 바꾸고 서명을 비운 토큰.
2. RS256 공개키 바이트를 HS256 시크릿으로 사용해 서명한 토큰.
3. RS256으로 서명했지만 `kid`가 없는 토큰(JWKS에 서명 키가 여러 개일 때 매칭 결과 확인).
4. 존재하지 않는 `kid`를 넣은 토큰. 401과 함께 JWKS 조회 횟수가 제한되는지 확인.
5. `exp`가 지난 토큰, `exp`가 아예 없는 토큰.
6. `nbf`가 미래인 토큰.
7. 다른 `iss`나 다른 `aud`로 서명한 토큰.
8. 같은 키로 서명했지만 `typ`이 다른 종류 토큰(예: ID Token을 API에 제시).
9. 헤더에 `jku`나 `jwk`를 넣어 공격자 키를 가리키게 한 토큰.
10. 헤더에 `alg`나 `kid`를 중복으로 넣은 토큰.

### 7.3 장애·의심 상황 진단 순서

JWT 관련 401이 갑자기 늘거나 200이 나와서는 안 될 요청이 통과할 때는 다음 순서로 좁힙니다.

1. **실패 이유 코드 확인**: `unsupported_alg`·`unknown_kid`·`signature_invalid`·`expired`·`bad_issuer`·`bad_audience` 중 무엇인지 본다. `unknown_kid`가 급증하면 키 회전 순서나 공격 시도를, `signature_invalid`가 급증하면 키 불일치·알고리즘 혼동 시도를 의심합니다.
2. **발급기와 검증기 버전 대조**: 발급기가 지금 어떤 `kid`와 `alg`로 서명하는지, 검증기 JWKS 응답에 그 `kid`가 있는지, 응답 캐시 헤더는 무엇인지 확인합니다.
3. **설정과 의존성 확인**: `jws-algorithms`, `issuer-uri`, `audiences`, `jwk-set-uri`가 의도대로 들어갔는지, 최근 라이브러리 업그레이드나 JDK 변경이 있었는지 봅니다. Spring Security 7처럼 기본 `typ` 검증이 추가된 버전으로 올린 뒤 `at+jwt` 토큰이 거부되는 사례도 여기서 잡힙니다.
4. **재현 토큰으로 경계 확인**: 7.2절의 음성 테스트 토큰으로 각 검증 단계가 실제로 동작하는지 확인합니다. 운영 토큰은 로그·티켓에 붙이지 않습니다.
5. **회복 확인**: 설정을 고친 뒤에는 새 토큰과 이전 토큰이 각각 기대대로 통과·거부되는지, JWKS 조회 지표가 정상 범위인지 확인합니다.

> JWT 검증의 핵심은 서명 알고리즘을 잘 고르는 것이 아니라, 토큰이 보낸 `alg`·`kid`·`jku`·클레임을 신뢰 경계 안의 허용 목록과 JWKS, 검증기 설정에 대조한 뒤 하나라도 어긋나면 계산 전에 거부하는 것입니다. 키는 충분한 엔트로피로 만들고, 회전은 "공개키 먼저, 서명은 나중, 제거는 마지막" 순서로 하고, 모든 실패는 이유 코드로 남겨 관찰합니다.

---

## 8. 참고 문서

- RFC 7515, JSON Web Signature (JWS): `https://www.rfc-editor.org/rfc/rfc7515`
- RFC 7517, JSON Web Key (JWK): `https://www.rfc-editor.org/rfc/rfc7517`
- RFC 7518, JSON Web Algorithms (JWA): `https://www.rfc-editor.org/rfc/rfc7518`
- RFC 7519, JSON Web Token (JWT): `https://www.rfc-editor.org/rfc/rfc7519`
- RFC 8725, JSON Web Token Best Current Practices (BCP 225): `https://www.rfc-editor.org/rfc/rfc8725`
- RFC 7638, JSON Web Key (JWK) Thumbprint: `https://www.rfc-editor.org/rfc/rfc7638`
- RFC 9068, JWT Profile for OAuth 2.0 Access Tokens: `https://www.rfc-editor.org/rfc/rfc9068`
- OWASP CheatSheetSeries, JSON Web Token Cheat Sheet: `https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html`
- NVD, CVE-2015-9235 (jsonwebtoken 알고리즘 혼동): `https://nvd.nist.gov/vuln/detail/CVE-2015-9235`
- NVD, CVE-2018-0114 (node-jose 내장 jwk 신뢰): `https://nvd.nist.gov/vuln/detail/CVE-2018-0114`
- NVD, CVE-2022-21449 (Java ECDSA 빈 서명): `https://nvd.nist.gov/vuln/detail/CVE-2022-21449`
- NVD, CVE-2022-29217 (PyJWT 키 혼동): `https://nvd.nist.gov/vuln/detail/CVE-2022-29217`
- NVD, CVE-2023-48223 (fast-jwt 알고리즘 혼동): `https://nvd.nist.gov/vuln/detail/CVE-2023-48223`
- Oracle Critical Patch Update Advisory, April 2022(CVE-2022-21449 영향 버전): `https://www.oracle.com/security-alerts/cpuapr2022.html`
- Auth0, Critical vulnerabilities in JSON Web Token libraries: `https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/`
- Spring Security Reference, OAuth 2.0 Resource Server JWT: `https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html`
- Spring Security 7.2.1 소스, `NimbusJwtDecoder.java`: `https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/NimbusJwtDecoder.java`
- Spring Security 7.2.1 소스, `JwtValidators.java`: `https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtValidators.java`
- Spring Security 7.2.1 소스, `JwtTimestampValidator.java`: `https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java`
- Spring Security 7.2.1 소스, `JwtTypeValidator.java`: `https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTypeValidator.java`
- Spring Security 7.2.1 소스, `JwtDecoderProviderConfigurationUtils.java`: `https://github.com/spring-projects/spring-security/blob/7.2.1/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtDecoderProviderConfigurationUtils.java`
- Spring Boot 4.2.1 소스, `JwtDecoderConfiguration.java`: `https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security-oauth2-resource-server/src/main/java/org/springframework/boot/security/oauth2/server/resource/autoconfigure/JwtDecoderConfiguration.java`
- Spring Boot 4.2.1 소스, `OAuth2ResourceServerProperties.java`: `https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security-oauth2-resource-server/src/main/java/org/springframework/boot/security/oauth2/server/resource/autoconfigure/OAuth2ResourceServerProperties.java`
- Nimbus JOSE+JWT 소스, `JWKSourceBuilder.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/source/JWKSourceBuilder.java`
- Nimbus JOSE+JWT 소스, `JWKSetBasedJWKSource.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/source/JWKSetBasedJWKSource.java`
- Nimbus JOSE+JWT 소스, `CachingJWKSetSource.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/source/CachingJWKSetSource.java`
- Nimbus JOSE+JWT 소스, `RateLimitedJWKSetSource.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/source/RateLimitedJWKSetSource.java`
- Nimbus JOSE+JWT 소스, `RemoteJWKSet.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/source/RemoteJWKSet.java`
- Nimbus JOSE+JWT 소스, `JWSVerificationKeySelector.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/proc/JWSVerificationKeySelector.java`
- Nimbus JOSE+JWT 소스, `DefaultJWTProcessor.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jwt/proc/DefaultJWTProcessor.java`
- Nimbus JOSE+JWT 소스, `JWKMatcher.java`: `https://github.com/Connect2id/nimbus-jose-jwt/blob/master/src/main/java/com/nimbusds/jose/jwk/JWKMatcher.java`
- jjwt 0.13.0 README: `https://github.com/jwtk/jjwt/blob/0.13.0/README.adoc`
- jjwt 0.13.0 소스, `DefaultJwtParser.java`: `https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/java/io/jsonwebtoken/impl/DefaultJwtParser.java`
- 관련 글: 백엔드 3편 OAuth 2.0 & OIDC: `https://find-marshmello.tistory.com/293`
- 관련 글: JWT 방식이 고보안으로 간주되는 이유: `https://find-marshmello.tistory.com/133`
- 관련 글: Spring Boot Actuator 노출 점검(heapdump·env로 키가 새는 경로): `https://find-marshmello.tistory.com/315`
- 관련 글: GitHub Actions pull_request_target 스크립트 인젝션: `https://find-marshmello.tistory.com/324`
- 관련 글: HTTP 요청 밀수(Request Smuggling): `https://find-marshmello.tistory.com/303`
