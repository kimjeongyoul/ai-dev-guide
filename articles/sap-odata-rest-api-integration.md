# [ERP 연동] SAP OData와 REST API 연동 패턴 — 레거시 ERP와 클라우드 서비스를 안전하게 잇는 법

사내 백오피스나 신규 클라우드 서비스에서 SAP의 전표·구매오더·사업파트너 데이터를 조회하거나 생성해야 하는 순간이 옵니다. 브라우저 주소창에 `$filter` 하나만 붙이면 될 것처럼 보이지만, 막상 붙여 보면 OData V2와 V4가 응답 포장부터 다르고, 온프레미스 게이트웨이는 CSRF 토큰과 세션 쿠키를 요구하며, 타임아웃으로 실패한 쓰기 요청을 그대로 재시도하면 ERP에 전표가 두 장 생깁니다. 레거시 ERP는 인터넷에 그대로 노출할 수 없고, 클라우드 서비스는 짧은 수명의 토큰과 통신 시나리오 단위 권한으로 동작합니다.

본 아티클에서는 SAP Gateway가 노출하는 OData V2·V4와 일반 REST API의 차이, 조회(페이징·필터·`$expand`·증분 수집)와 쓰기(`$batch`·낙관적 잠금·멱등성) 패턴, 온프레미스와 S/4HANA Cloud에서 서로 다른 인증·CSRF 처리, 그리고 레거시 ERP와 클라우드 서비스를 안전하게 잇는 아키텍처 패턴과 장애 대응 방법을 분석합니다.

이 글의 근거는 2026-12-31에 확인한 SAP Help Portal의 SAP Gateway Foundation(SAP_GWFND, 2025 FPS02 문서 기준) 문서와 CSRF 보호·`$batch` 처리 문서, OData 2.0(odata.org) 및 4.01(OASIS) 스펙, SAP Cloud SDK 문서, SAP S/4HANA Cloud Communication Arrangement 관련 문서입니다. 필자는 실제 SAP 시스템에 요청을 실행해 검증하지 않았으며, 본문의 요청·응답·설정은 문서에 정의된 형식과 필드명을 바탕으로 한 설명용 예시입니다. 특정 서비스의 경로, 쿼리 옵션 지원 여부, 필드명, 에러 코드는 서비스 버전과 커스터마이징에 따라 다를 수 있으므로 대상 시스템의 `$metadata`와 SAP Business Accelerator Hub(구 SAP API Business Hub)에서 반드시 확인해야 합니다.

이 블로그에는 이미 SAP Gateway의 개념을 정리한 [SAP NetWeaver Gateway란?](https://find-marshmello.tistory.com/96), [SAP CPI와 SAP RAP에 대한 명확한 개념 정리](https://find-marshmello.tistory.com/95), Kafka와 SSE로 비동기 전표 처리를 구성한 [SAP ERP 연동을 위한 비동기 전표 처리 시스템](https://find-marshmello.tistory.com/110)이 있습니다. 이 글은 그 입문 단계 이후, 실제로 붙이고 운영할 때 부딪히는 프로토콜·인증·트랜잭션·장애 처리의 세부를 다룹니다. 기존 글은 수정하지 않았습니다.

---

## 1. SAP 연동의 큰 그림 — OData는 REST 위에 쌓인 표준 규약이다

### 1.1 SAP가 밖으로 열어 주는 인터페이스의 종류

SAP ERP와 외부 시스템을 잇는 방법은 한 가지가 아닙니다. 레거시 환경에는 RFC/BAPI와 IDoc이 오래전부터 자리 잡고 있고, HTTP 기반으로는 SOAP 웹 서비스와 OData가 함께 존재합니다. 최근 S/4HANA와 SAP BTP에서는 OData V4(ABAP RAP 기반)와 커스텀 REST API가 늘고 있습니다.

실무에서 "SAP REST API"라고 부르는 것의 상당수는 사실 OData 서비스입니다. HTTP와 JSON을 쓰지만, `$metadata`로 스스로의 데이터 모델을 설명하고 `$filter`·`$select`·`$expand` 같은 표준 쿼리 옵션과 `$batch` 일괄 처리, ETag 기반 낙관적 잠금을 규격으로 갖춘다는 점이 일반 REST와 다릅니다.

- OData V2 — SAP Gateway(트랜잭션 `SEGW`로 만든 서비스, `API_BUSINESS_PARTNER`, `API_SALES_ORDER_SRV` 등 다수의 S/4HANA 표준 API). SAP Gateway는 AS ABAP 7.00부터 OData V2를, 7.50부터 OData V4를 지원합니다.
- OData V4 — ABAP RAP 또는 S/4HANA Cloud의 최신 API. 경로가 `/sap/opu/odata4/...` 형태이고 응답 형식이 V2와 다릅니다.
- SOAP / RFC·BAPI / IDoc — 표준 API가 없거나, 대량 배치·비동기 전표 연동처럼 RFC/IDoc이 정해진 업무에서는 지금도 쓰입니다.
- 커스텀 REST API — SAP 안의 기능을 얇게 감싼 자체 HTTP API, 또는 SAP BTP Integration Suite(CAP/CPI)에서 만든 API.

V2와 V4는 같은 제품의 설정 차이가 아니라 서로 다른 프로토콜입니다. V2용으로 만든 클라이언트 코드는 V4 서비스에서 동작하지 않습니다.

### 1.2 일반 REST API와 SAP OData의 차이

| 관점 | 일반 REST API(OpenAPI 기준) | SAP OData |
|---|---|---|
| 스키마 정의 | OpenAPI 문서(JSON/YAML)로 사람이 읽고 코드를 생성 | `$metadata`(EDMX/CSDL XML)로 기계가 읽고 클라이언트가 해석 |
| 조회 방식 | 엔드포인트와 쿼리 파라미터를 API마다 설계 | 리소스 하나에 표준 쿼리 옵션(`$filter`, `$select`, `$expand`, `$orderby`, `$top`, `$skip`) |
| 페이징 | API마다 `page`, `cursor`, `offset` | `$top`/`$skip`, 서버 드리븐 페이징의 `__next`(V2) 또는 `@odata.nextLink`(V4) |
| 부분 수정 | `PATCH` 자유 설계 | V2는 `MERGE`(또는 `PUT`), V4는 `PATCH`, ETag와 `If-Match` 규격 |
| 일괄 처리 | 별도 배치 API 또는 없음 | `$batch`(multipart/mixed, changeset 단위 원자성) |
| 동시성 제어 | 헤더·버전 필드를 API마다 설계 | 엔티티 ETag와 `If-Match`/`If-None-Match` |
| 에러 형식 | 자유 형식 | OData 에러 포맷(V2는 `error.message.value`, V4는 `error.message`로 서로 다름) |
| 커서 일관성 | 구현에 따라 다름 | 서버 드리븐 페이징은 동일 스냅샷을 보장하는 방식으로 정의 |

### 1.3 그래도 REST 래퍼가 필요한 경우

SAP 표준 기능을 그대로 쓰는 조회·등록이라면 OData를 직접 호출하는 편이 짧습니다. 반대로 아래와 같은 경우에는 사내 어댑터 서비스에서 OData를 감싸 일반 REST로 노출하는 것이 낫습니다.

- SAP 엔티티가 수백 개 컬럼으로 넓고, 사내 도메인 모델과 이름·구조가 어긋나서 클라이언트가 SAP 스키마를 알아야만 할 때
- 여러 클라이언트(백오피스, 모바일, 파트너 서비스)가 각자 CSRF 토큰과 재시도, 에러 파싱을 중복 구현하게 될 때
- SAP 서비스의 쿼리 옵션 지원 범위가 제각각이라, 허용된 조회 조건과 페이징 정책을 한 곳에서 강제해야 할 때
- 향후 다른 ERP나 내부 DB로 교체될 가능성이 있어 SAP 의존을 한 계층에 가둬야 할 때

---

## 2. OData V2와 V4 — 복사해서 옮기면 깨지는 지점

### 2.1 서비스 경로와 등록

V2 서비스는 보통 `/sap/opu/odata/sap/<SERVICE>/` 형태입니다. 네임스페이스가 있는 개발 서비스는 `/sap/opu/odata/<namespace>/<service>/`가 되고, 온프레미스 시스템에는 클라이언트를 지정하는 `sap-client=100` 같은 쿼리 파라미터가 필요합니다. 서비스 활성화와 ICG/SICF 노드 등록은 `/IWFND/MAINT_SERVICE`에서 관리합니다.

V4 서비스는 `/sap/opu/odata4/...` 아래의 서비스 그룹 구조를 쓰며, 게이트웨이 설정은 `/IWFND/V4_ADMIN`에서 관리합니다. 경로의 서비스 그룹·서비스 이름은 서비스마다 다르므로, 하드코딩하기 전에 SAP Business Accelerator Hub의 API 문서와 실제 `$metadata`의 `@odata.context` 값을 기준으로 삼아야 합니다.

| 구분 | OData V2 | OData V4 |
|---|---|---|
| 서비스 경로 예 | `/sap/opu/odata/sap/API_BUSINESS_PARTNER/` | `/sap/opu/odata4/sap/<service-group>/.../<service>/<version>/` |
| 서비스 관리 트랜잭션 | `/IWFND/MAINT_SERVICE` | `/IWFND/V4_ADMIN` |
| 주로 쓰는 곳 | 기존 S/4HANA·ECC 표준 API, SAP Gateway(SEGW) 서비스 | ABAP RAP 기반 서비스, S/4HANA Cloud 신규 API |

### 2.2 JSON 응답 포장 — 가장 먼저 깨지는 곳

V2의 JSON 응답은 `d`라는 래퍼 객체 안에 결과가 들어가고, 컬렉션은 다시 `results` 배열로 감싸집니다. 엔티티마다 `__metadata`가 붙고, 날짜(`Edm.DateTime`) 값은 `/Date(에폭 밀리초)/` 형태의 문자열로 내려옵니다. V4는 `d` 없이 `@odata.context`와 `value` 배열을 쓰고, 날짜는 ISO 8601 문자열입니다.

아래 두 예시는 형식을 설명하기 위한 것으로, 값과 ID는 가상입니다.

V2 요청과 응답입니다.

```
GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner
    ?$filter=LastChangeDate ge datetime'2026-12-01T00:00:00'
    &$select=BusinessPartner,BusinessPartnerName,LastChangeDate
    &$orderby=LastChangeDate asc
    &$top=100
    &$inlinecount=allpages
    &$format=json
    &sap-client=100 HTTP/1.1
Host: sap-erp.example.com:44300
Authorization: Basic <base64(통신사용자:비밀번호)>
Accept: application/json
```

```json
{
  "d": {
    "results": [
      {
        "__metadata": {
          "id": "https://sap-erp.example.com:44300/sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner('0000000001')",
          "uri": "https://sap-erp.example.com:44300/sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner('0000000001')",
          "type": "API_BUSINESS_PARTNER.A_BusinessPartner",
          "etag": "W/\"20261201093000\""
        },
        "BusinessPartner": "0000000001",
        "BusinessPartnerName": "예시 주식회사",
        "LastChangeDate": "/Date(1796112000000)/"
      }
    ],
    "__count": "1",
    "__next": "https://sap-erp.example.com:44300/sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner?$filter=...&$skiptoken=100"
  }
}
```

V4 요청과 응답입니다. 경로의 `...` 부분은 서비스별 값이 들어가는 자리입니다.

```
GET /sap/opu/odata4/sap/<service-group>/.../<service>/0001/A_SalesOrder
    ?$filter=LastChangeDate ge 2026-12-01T00:00:00Z
    &$select=SalesOrder,SalesOrderType,LastChangeDate
    &$orderby=LastChangeDate asc
    &$top=100
    &$count=true HTTP/1.1
Host: my123456-api.s4hana.cloud.sap
Authorization: Bearer <access-token>
Accept: application/json
```

```json
{
  "@odata.context": "https://my123456-api.s4hana.cloud.sap/sap/opu/odata4/.../$metadata#A_SalesOrder",
  "@odata.count": 1,
  "value": [
    {
      "@odata.etag": "W/\"20261201093000\"",
      "SalesOrder": "0000001234",
      "SalesOrderType": "OR",
      "LastChangeDate": "2026-12-01T09:30:00Z"
    }
  ],
  "@odata.nextLink": "https://my123456-api.s4hana.cloud.sap/sap/opu/odata4/.../A_SalesOrder?$filter=...&$skiptoken=100"
}
```

V2의 `/Date(...)/` 값을 그냥 문자열로 다루면 날짜 비교나 역직렬화가 어긋납니다. Java 진영에서는 SAP Cloud SDK의 VDM이나 커스텀 `JsonDeserializer`로 에폭 밀리초를 `OffsetDateTime` 등으로 변환하고, 클라이언트 시간대가 아니라 서버가 준 절대 시각으로 해석해야 합니다.

### 2.3 쿼리 옵션과 메서드 차이

| 목적 | OData V2 | OData V4 |
|---|---|---|
| 전체 개수 함께 받기 | `$inlinecount=allpages` → `__count` | `$count=true` → `@odata.count` |
| 개수만 받기 | `/$count` | `/$count` |
| 다음 페이지 링크 | 응답의 `__next` | 응답의 `@odata.nextLink` |
| 부분 수정 | `MERGE`(서비스에 따라 `PATCH`/`PUT`) | `PATCH` |
| 날짜 리터럴 | `datetime'2026-12-01T00:00:00'` | `2026-12-01T00:00:00Z` (따옴표 없음) |
| 부분 문자열 검색 | `substringof('값', 필드)` | `contains(필드,'값')` |
| 중첩 expand 옵션 | 제한적 | `$expand=to_Item($select=Material)` 형태 지원 |
| 포맷 지정 | `$format=json` | `Accept: application/json` (V4에는 `$format` 쿼리 옵션이 없음) |

V2의 `$inlinecount`와 V4의 `$count`를 바꿔 쓰면 V2에서는 옵션이 무시되거나 오류가 나고, V4에서는 개수가 오지 않습니다. `substringof`와 `contains`도 마찬가지로, 다른 버전의 서비스에서 복사한 필터는 그대로 동작하지 않습니다.

### 2.4 Gateway가 쿼리 옵션을 어디까지 지원하는지

SAP Gateway 문서는 쿼리 옵션을 두 부류로 나눕니다. `$select`, `$count`, `$expand`, `$format`, `$links`, `$value`는 프레임워크가 자동으로 제공하지만, `$orderby`, `$top`, `$skip`, `$filter`, `$inlinecount`, `$skiptoken`은 데이터 프로바이더(ABAP DPC 구현)가 처리해야 동작합니다.

| 구분 | 쿼리 옵션 | 실무 의미 |
|---|---|---|
| 프레임워크 자동 지원 | `$select`, `$count`, `$expand`, `$format`, `$links`, `$value` | 서비스 구현과 무관하게 동작 |
| 데이터 프로바이더 구현 필요 | `$orderby`, `$top`, `$skip`, `$filter`, `$inlinecount`, `$skiptoken` | 서비스가 해당 옵션을 처리하는지 먼저 확인해야 함 |

이 구분이 실무에서 중요한 이유는, 같은 이름의 OData 서비스라도 필터·정렬·서버 페이징을 지원하는지가 서비스마다 다르기 때문입니다. 옵션을 붙였는데 결과가 필터링되지 않은 전체 목록처럼 보이거나, 반대로 지원하지 않는다는 오류가 오면 클라이언트의 쿼리 문자열을 의심하기 전에 서비스 구현과 `$metadata`를 먼저 확인해야 합니다. 필터를 서버에 맡길지, 필요한 범위만 받아 클라이언트에서 다시 거를지도 계약으로 정해 두는 편이 안전합니다.

OData 스펙의 `Prefer: odata.maxpagesize` 헤더는 서비스가 존중할 의무가 없는 선호값입니다. SAP 게이트웨이 서비스에서 실제로 페이지 크기가 바뀌는지는 버전과 서비스에 따라 다르므로, 지원된다고 가정하지 말고 실제 응답의 페이지 크기로 확인해야 합니다.

---

## 3. 인증과 세션 — 온프레미스와 클라우드는 다르게 동작한다

### 3.1 온프레미스 SAP Gateway

온프레미스 S/4HANA나 ECC의 OData 서비스는 보통 사내망 안에서 Basic 인증(통신 전용 사용자)과 HTTPS로 호출합니다. 이때 계정은 사람이 쓰는 대화형 사용자가 아니라 권한을 최소화한 통신 사용자여야 하며, 클라이언트 파라미터(`sap-client`)를 요청마다 붙여야 합니다.

- 사내망 밖의 클라우드 서비스가 온프레미스 SAP를 호출할 때는 ERP를 인터넷에 직접 열지 않습니다. VPN·전용선, 또는 SAP Cloud Connector를 통한 SAP BTP Integration Suite 경유가 일반적입니다.
- 불가피하게 리버스 프록시로 노출할 때는 `/sap/opu/odata/...` 경로만 허용하고, IP 허용목록·요청 크기 제한·속도 제한·TLS 종단을 적용합니다.
- OAuth 2.0을 쓸 경우에는 SAP BTP(XSUAA) 같은 인증 서버를 경유한 클라이언트 자격 증명 흐름을 구성합니다. 토큰을 받는 곳과 토큰을 검증하는 곳(게이트웨이)이 서로 신뢰하도록 연결해야 합니다.

### 3.2 S/4HANA Cloud — 통신 시스템, 통신 시나리오, 통신 사용자

S/4HANA Cloud는 개별 API를 여는 대신 통신 시나리오(Communication Scenario) 단위로 접근을 허용합니다. 예를 들어 사업파트너 API는 `SAP_COM_0008`, 제품 마스터는 `SAP_COM_0009`, 판매오더는 `SAP_COM_0109` 같은 시나리오로 묶여 있습니다.

1. 통신 시스템(Communication System)을 만들고 인바운드 통신 사용자(Communication User)를 등록합니다.
2. 통신 시나리오를 골라 통신 배치(Communication Arrangement)를 만들고, 어떤 시스템과 사용자에게 어떤 API를 허용할지 정합니다.
3. 인증 방식으로 사용자 이름/비밀번호 또는 OAuth 2.0을 선택합니다. OAuth 2.0이면 통신 시스템에서 클라이언트 ID와 시크릿이 발급되고, 토큰 엔드포인트는 보통 API 호스트의 `/sap/bc/sec/oauth2/token`입니다.
4. 통신 배치에 활성화된 시나리오에 속하지 않은 API는 같은 토큰으로 호출해도 403이 돌아옵니다.

| 항목 | 온프레미스 SAP Gateway | S/4HANA Cloud |
|---|---|---|
| 권한 부여 단위 | 사용자 권한 롤과 서비스 권한(`/IWFND/MAINT_SERVICE` 활성화) | 통신 시나리오와 통신 배치, 비즈니스 카탈로그 |
| 대표 인증 | Basic(통신 사용자) + HTTPS, 또는 OAuth 2.0(인증 서버 경유) | Basic(통신 사용자) 또는 OAuth 2.0 클라이언트 자격 증명 |
| 클라이언트 지정 | `sap-client=100` 파라미터 | 테넌트가 호스트로 분리되어 불필요 |
| 토큰 발급 | 인증 서버 설정에 따름 | `https://<tenant>-api.<domain>/sap/bc/sec/oauth2/token` |
| 네트워크 경로 | 사내망·VPN, Cloud Connector 경유 | API 호스트로 HTTPS 아웃바운드 |

OAuth 2.0 토큰은 수명이 짧으므로(예시 형식의 응답에서 `expires_in`으로 초 단위 만료 시간이 내려옵니다) 토큰을 캐시하되 만료 몇 분 전에 갱신하고, 클라이언트 시크릿은 코드나 저장소가 아니라 비밀 관리 수단에 둡니다. 토큰 응답 예시는 다음과 같은 형태입니다.

```
POST /sap/bc/sec/oauth2/token HTTP/1.1
Host: my123456-api.s4hana.cloud.sap
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<client-id>&client_secret=<client-secret>
```

```json
{
  "access_token": "<token>",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

같은 호스트에서 통신 배치의 시나리오를 새로 활성화하더라도 이미 발급된 토큰에는 바로 반영되지 않을 수 있다는 점도 운영 시 기억해 둘 만합니다. 권한을 넓힌 뒤 첫 호출이 403이면 토큰을 새로 받아 다시 시도해 보세요.

### 3.3 CSRF 토큰 — 변경 요청 전에 반드시 거치는 절차

SAP Gateway는 데이터를 바꾸는 요청(`POST`, `PUT`, `MERGE`, `PATCH`, `DELETE`)에 CSRF(Cross-Site Request Forgery) 토큰을 요구합니다. `$batch`는 항상 `POST`이므로 `$batch`에도 토큰이 필요합니다.

흐름은 다음과 같습니다.

1. 변경 요청을 보내기 전에, 인증된 상태로 서비스 루트(예: `/sap/opu/odata/sap/API_SALES_ORDER_SRV/`)에 `X-CSRF-Token: Fetch` 헤더를 붙여 `GET`(또는 `HEAD`)을 보냅니다. `$metadata` 주소가 아니라 서비스 루트에서 받는 것이 안전합니다.
2. 응답 헤더의 `X-CSRF-Token` 값과 `Set-Cookie`로 내려온 세션 쿠키를 함께 저장합니다. 토큰은 인증에 성공한 뒤에만 발급되므로, 인증이 없는 공개 서비스에는 이 보호가 적용되지 않습니다.
3. 이후의 모든 변경 요청에 `X-CSRF-Token: <토큰>`과 그 세션 쿠키를 함께 보냅니다. 토큰은 사용자 세션에 묶여 있어, 쿠키 없이 토큰만 보내면 검증에 실패합니다.
4. 세션이 만료되거나 서버가 재시작되거나 다른 인스턴스로 라우팅되면 `403 Forbidden`과 함께 응답 헤더에 `X-CSRF-Token: Required`, 본문에 "CSRF token validation failed"가 돌아옵니다. 이때 토큰과 세션을 새로 받아 한 번만 재시도하고, 두 번째 403은 권한 문제로 보고 실패 처리합니다.

구 버전 호환 모드(SP02 호환)로 설정된 서비스는 토큰 대신 `X-Requested-With: XMLHttpRequest` 헤더만 검사합니다. 어느 모드인지는 SICF 노드의 `~CHECK_CSRF_TOKEN` 파라미터로 정해지므로, 클라이언트는 두 가지를 함께 보내는 편이 안전합니다. `X-Requested-With: XMLHttpRequest`는 표준 모드에서도 무해합니다.

멀티 인스턴스 게이트웨이 앞에 로드밸런서가 있다면, 토큰을 받은 세션과 변경 요청이 같은 인스턴스로 가도록 세션 고정(sticky session)을 설정하거나, 인스턴스별로 토큰과 쿠키를 따로 보관해야 합니다. 토큰을 한 번 받아 모든 인스턴스에 공유하면 간헐적인 403이 발생합니다.

### 3.4 Spring WebClient로 토큰과 세션 쿠키 관리하기

아래 코드는 서비스 루트별로 CSRF 토큰과 세션 쿠키를 보관하고, 403이 나면 한 번만 재발급하는 예시입니다. Reactor Netty 기반 `WebClient`는 기본적으로 쿠키를 저장하지 않으므로, `Set-Cookie`에서 뽑은 쿠키를 저장해 두었다가 `Cookie` 헤더로 직접 보내야 합니다.

```java
// 예시: 서비스별 CSRF 토큰 + 세션 쿠키 보관 (import 생략)
final class CsrfSession {
    final String token;
    final String cookie;

    CsrfSession(String token, String cookie) {
        this.token = token;
        this.cookie = cookie;
    }
}

class SapCsrfManager {
    private final WebClient http; // Basic 인증 또는 Bearer 토큰을 기본 헤더로 넣어 둔 클라이언트
    private final Map<String, CsrfSession> cache = new ConcurrentHashMap<>();

    SapCsrfManager(WebClient http) {
        this.http = http;
    }

    Mono<CsrfSession> session(String serviceRoot) {
        return Mono.defer(() -> {
            CsrfSession cached = cache.get(serviceRoot);
            return cached != null ? Mono.just(cached) : fetch(serviceRoot);
        });
    }

    Mono<CsrfSession> renew(String serviceRoot) {
        cache.remove(serviceRoot);
        return fetch(serviceRoot);
    }

    private Mono<CsrfSession> fetch(String serviceRoot) {
        return http.get()
                .uri(serviceRoot) // .../sap/opu/odata/sap/API_SALES_ORDER_SRV/  ($metadata 아님)
                .header("X-CSRF-Token", "Fetch")
                .header("X-Requested-With", "XMLHttpRequest")
                .exchangeToMono(resp -> {
                    String token = resp.headers().firstValue("X-CSRF-Token").orElse(null);
                    String cookie = resp.headers().values("Set-Cookie").stream()
                            .map(c -> c.split(";", 2)[0])
                            .collect(Collectors.joining("; "));
                    if (!resp.statusCode().is2xxSuccessful() || token == null) {
                        return resp.bodyToMono(String.class).defaultIfEmpty("")
                                .flatMap(body -> Mono.error(
                                        new SapCsrfException(resp.statusCode().value(), body)));
                    }
                    CsrfSession s = new CsrfSession(token, cookie);
                    cache.put(serviceRoot, s);
                    return Mono.just(s);
                });
    }
}
```

이 매니저를 쓰는 변경 호출은 다음과 같은 모양이 됩니다. 403이 왔을 때 응답 헤더에 `X-CSRF-Token` 관련 값이 있으면 CSRF 실패로 보고 토큰을 새로 받아 한 번만 재시도합니다.

```java
Mono<SalesOrderCreated> createOrder(SalesOrderRequest request) {
    String root = props.serviceRoot();
    return csrf.session(root)
            .flatMap(s -> postOrder(root, s, request))
            .onErrorResume(SapCsrfException.class,
                    e -> csrf.renew(root).flatMap(s -> postOrder(root, s, request)));
}

private Mono<SalesOrderCreated> postOrder(String root, CsrfSession s, SalesOrderRequest request) {
    return http.post()
            .uri(root + "A_SalesOrder")
            .header("X-CSRF-Token", s.token)
            .header("Cookie", s.cookie)
            .header("X-Requested-With", "XMLHttpRequest")
            .contentType(MediaType.APPLICATION_JSON)
            .accept(MediaType.APPLICATION_JSON)
            .bodyValue(request)
            .retrieve()
            .onStatus(status -> status.value() == 403,
                    resp -> resp.headers().firstValue("X-CSRF-Token").isPresent()
                            ? Mono.error(new SapCsrfException(403, "CSRF token validation failed"))
                            : Mono.error(new SapForbiddenException()))
            .bodyToMono(SalesOrderCreatedV2.class)
            .map(SalesOrderCreatedV2::d);
}
```

토큰과 세션을 캐시할 때는 만료 시간을 두거나, 주기적으로 토큰을 갱신해 오래 유휴 상태인 세션이 403을 내지 않게 하는 편이 좋습니다. 여러 인스턴스로 서비스가 확장되면 캐시를 각 인스턴스가 따로 갖는지, 공유 캐시를 쓸지 먼저 정해야 합니다(세션 쿠키는 인스턴스에 묶일 수 있습니다).

---

## 4. 조회 패턴 — 페이징, 필터, $expand, 증분 수집

### 4.1 $select와 $filter — 필요한 것만 요청한다

SAP 표준 엔티티는 컬럼이 매우 넓습니다. `$select`를 빠뜨리면 쓰지도 않을 수십~수백 개 필드가 JSON으로 내려와 네트워크와 역직렬화 비용이 커집니다. 목록 조회에서는 `$select`로 실제로 쓰는 필드만 지정하고, 헤더와 아이템처럼 상세가 필요할 때만 필드를 늘립니다.

`$filter`는 문서번호·날짜·회사코드·플랜트처럼 선택도가 높고 인덱스가 있을 만한 필드를 중심으로 겁니다. SAP Gateway 서비스가 내부적으로 BAPI나 RFC를 호출하는 경우, 필터 조건이 그 인터페이스의 선택 조건으로 전달되지 않으면 백엔드에서 넓게 읽고 거르는 동작이 됩니다. 필터를 붙였는데 응답 시간이 줄지 않는다면 서비스 구현을 확인해야 합니다.

필터 문자열을 만들 때는 OData 리터럴 규칙을 지켜야 합니다. 문자열 안의 작은따옴표는 `''`로 두 번 써서 이스케이프하고, 날짜는 V2(`datetime'...'`)와 V4(ISO 8601)의 문법을 각각 맞춥니다. 사용자 입력을 문자열 연결로 붙이면 필터 인젝션과 문법 오류가 함께 생기므로, 값은 파라미터로 바인딩하거나 별도 이스케이프 함수를 거칩니다.

### 4.2 페이징 — next link를 따라가는 것이 기본

조회 결과가 서버가 정한 페이지 크기보다 크면 응답에 다음 페이지 링크가 붙습니다. V2는 `d.__next`, V4는 `@odata.nextLink`이고, 이 값을 그대로 다음 요청의 URL로 사용하는 것이 서버 드리븐 페이징입니다. 서버는 동일한 스냅샷을 보장하는 방식으로 페이지를 나누므로, 페이지를 넘기는 사이에 데이터가 바뀌어도 누락·중복이 생기지 않습니다.

반대로 클라이언트가 `$top`과 `$skip`으로 페이지를 직접 나누면, 페이지 사이에 데이터가 추가·삭제됐을 때 행이 중복되거나 건너뛰어질 수 있고, `$skip` 값이 커질수록 앞의 행을 버리는 비용 때문에 느려집니다. 고정 크기 추출처럼 전체를 한 번에 내려받는 작업에는 `$orderby=<키> asc`와 키 범위 필터(`Key gt '마지막키'`)를 조합하는 방식이 안정적입니다.

`$inlinecount=allpages`(V2)와 `$count=true`(V4)는 전체 개수를 세는 별도 집계를 유발하므로 화면 번호 표시처럼 꼭 필요한 곳에만 씁니다. 페이지 크기를 크게 잡으면 게이트웨이와 ICM의 타임아웃, 메모리 한도를 압박하므로, 실무에서는 수백 행 단위 페이지로 나눠 스트리밍 처리하는 편이 안전합니다.

```java
// 예시: V2 피드에서 __next를 따라가며 모든 페이지를 흘려보낸다 (import 생략)
@JsonIgnoreProperties(ignoreUnknown = true)
record V2Feed<T>(D<T> d) {
    @JsonIgnoreProperties(ignoreUnknown = true)
    record D<T>(List<T> results,
                @JsonProperty("__next") String next,
                @JsonProperty("__count") String count) {}
}

Flux<BusinessPartner> readAllPartners(URI firstUri) {
    return fetchPage(firstUri)
            .expand(page -> page.d().next() == null
                    ? Mono.empty()
                    : fetchPage(URI.create(page.d().next())))
            .flatMapIterable(page -> page.d().results());
}

private Mono<V2Feed<BusinessPartner>> fetchPage(URI uri) {
    return http.get().uri(uri).accept(MediaType.APPLICATION_JSON)
            .retrieve()
            .bodyToMono(new ParameterizedTypeReference<V2Feed<BusinessPartner>>() {});
}
```

`expand` 연산자는 페이지 간 상태를 들고 있으므로, 수만 건을 한 번에 흘려보내야 한다면 페이지 단위로 처리하고 저장하는 워커 쪽으로 옮기는 편이 메모리에 안전합니다. V4에서는 `V2Feed` 대신 `value`와 `@odata.nextLink`를 매핑하는 레코드를 씁니다.

### 4.3 $expand — 왕복을 줄이지만 응답은 커진다

헤더와 아이템처럼 부모-자식 관계가 있는 엔티티를 조회할 때, 부모 목록을 받은 뒤 자식마다 다시 호출하면 N+1 왕복이 생깁니다. `$expand`를 쓰면 한 번의 요청으로 연관 엔티티까지 받을 수 있습니다.

다만 `$expand`는 응답 크기를 곱셈으로 늘립니다. 부모 100건에 자식이 각각 50건이면 5,000건이 한 응답에 실립니다. 목록 화면에서는 `$expand`를 걸지 않고, 상세 화면에서만 쓰거나 `$select`로 expand 대상 필드를 줄이는 편이 낫습니다. V4는 `$expand=to_Item($select=Material,Quantity)`처럼 중첩 옵션을 지원하지만, V2는 중첩 옵션 지원이 제한적이고 서비스에 따라 `$expand` 자체가 지원되지 않을 수도 있습니다. `$metadata`의 내비게이션 속성 이름과 서비스 문서를 확인한 뒤 사용합니다.

### 4.4 증분 수집 — 타임스탬프 필터의 경계를 다루는 법

전체를 매번 다시 받을 수 없는 큰 엔티티는 마지막 변경 시각 이후만 읽는 증분 수집을 씁니다. `$filter=LastChangeDate gt datetime'<마지막 수집 시각>'`과 `$orderby=LastChangeDate asc` 조합이 기본형입니다.

경계에서 자주 틀리는 지점이 있습니다.

- 같은 타임스탬프에 여러 건이 바뀔 수 있으므로, `gt`만 쓰면 마지막으로 읽은 시각과 같은 시각의 다른 행을 놓칠 수 있습니다. `ge`로 읽고 대상 키 기준으로 중복을 제거(멱등 upsert)하는 편이 안전합니다.
- 필터에 쓰는 시각은 클라이언트의 로컬 시각이 아니라 SAP 시스템이 값에 기록한 시간대 기준이어야 합니다. 클라이언트 로컬 시각을 그대로 넣으면 시간대 차이만큼 누락되거나 중복됩니다.
- 페이지를 넘기는 동안 새 변경이 생기면 다음 실행에서 다시 잡히므로, 체크포인트는 "이번 실행에서 마지막으로 성공적으로 커밋한 최대 변경 시각"을 저장합니다. 데이터 저장과 체크포인트 갱신은 같은 트랜잭션(또는 같은 커밋)으로 묶어야, 중간에 죽었을 때 누락되지 않습니다.
- OData V4에는 delta link(`@odata.deltaLink`)와 변경 추적(`Prefer: odata.track-changes`)이 정의되어 있지만, 서비스가 이를 구현했을 때만 동작합니다. 지원 여부를 확인할 수 없으면 타임스탬프 폴링을 기본으로 둡니다.

| 페이징 전략 | 방법 | 장점 | 주의점 |
|---|---|---|---|
| 서버 드리븐 페이징 | 응답의 `__next`(V2) / `@odata.nextLink`(V4)를 따라감 | 일관된 스냅샷, 깊은 페이지에서도 비용이 누적되지 않음 | 서비스가 `$skiptoken`을 구현해야 함, 링크 전체를 저장·전달해야 함 |
| 클라이언트 페이징 | `$top` + `$skip` | 구현이 단순 | 페이지 사이 변경 시 누락·중복, 깊은 `$skip`에서 느려짐 |
| 키 범위 페이징 | `$orderby=키` + `키 gt 마지막키` + `$top` | 깊은 페이지에서도 안정적, 재개 가능 | 정렬·필터 구현이 필요, 키가 단조 증가해야 함 |
| 증분 폴링 | 변경 시각 필터(`ge`) + 키 기준 업서트 | 전체 재수집을 피함 | 경계 중복 처리, 체크포인트와 데이터의 원자적 커밋 필요 |

---

## 5. 쓰기 패턴 — $batch, 낙관적 잠금, 그리고 멱등성

### 5.1 단건 쓰기와 낙관적 잠금

생성은 `POST`, 부분 수정은 V2에서 `MERGE`(또는 `PATCH`/`PUT`), V4에서 `PATCH`, 삭제는 `DELETE`입니다. 수정과 삭제에는 ETag 기반의 `If-Match` 헤더를 붙여, 내가 읽은 이후 다른 사람이 그 행을 바꿨다면 덮어쓰지 않도록 합니다.

- V2 엔티티의 ETag는 `__metadata.etag`, V4는 `@odata.etag`에 있습니다.
- ETag 없이 수정하면 서비스 설정에 따라 `428 Precondition Required`, ETag가 현재 값과 다르면 `412 Precondition Failed`가 돌아옵니다. 이때는 엔티티를 다시 읽어 최신 ETag로 재시도하거나 사용자에게 충돌을 알립니다.
- `If-Match: *`는 "현재 값과 무관하게 덮어쓰기"이므로, 동시 수정을 덮어써도 되는 경우에만 씁니다.
- 생성 성공은 `201 Created`와 `Location`, 수정·삭제 성공은 `204 No Content`가 일반적입니다.
- 헤더와 아이템을 한 번에 만드는 딥 인서트를 지원하는 서비스도 있지만, 내비게이션 속성 이름과 필수 필드, 지원 여부가 서비스마다 다르므로 `$metadata`와 API 문서로 확인한 뒤 사용합니다.

### 5.2 $batch — 여러 요청을 한 번에, changeset은 하나의 작업 단위

여러 건을 하나씩 호출하면 왕복 횟수와 CSRF·세션 처리 비용이 커집니다. OData의 `$batch`는 여러 조회와 변경 요청을 `multipart/mixed` 하나로 묶어 `POST $batch`로 보냅니다.

- 요청의 `Content-Type`은 `multipart/mixed; boundary=batch_<값>`입니다.
- 조회 요청은 각각 `Content-Type: application/http`, `Content-Transfer-Encoding: binary` 파트로 들어갑니다.
- 변경 요청은 `multipart/mixed; boundary=changeset_<값>`인 changeset 파트로 묶습니다. changeset은 원자적 단위(모두 성공하거나 모두 실패)이며, 조회 요청을 changeset 안에 넣을 수 없고 changeset을 중첩할 수도 없습니다.
- 응답은 `multipart/mixed`로 오고 요청과 같은 순서로 결과가 옵니다. 요청 하나의 응답은 상태 코드 라인과 헤더, 본문으로 이루어집니다. OData 2.0 스펙은 `202 Accepted`를 규정하지만, SAP Gateway는 보통 `200 OK`와 `multipart/mixed` 응답을 돌려줍니다.

```
POST /sap/opu/odata/sap/API_SALES_ORDER_SRV/$batch HTTP/1.1
Host: sap-erp.example.com:44300
Authorization: Basic <base64(통신사용자:비밀번호)>
X-CSRF-Token: <토큰>
Cookie: SAP_SESSIONID_XXX=<세션값>
Content-Type: multipart/mixed; boundary=batch_6f2a1c

--batch_6f2a1c
Content-Type: application/http
Content-Transfer-Encoding: binary

GET A_SalesOrder('0000001234')?$select=SalesOrder,SalesOrderType HTTP/1.1
Accept: application/json

--batch_6f2a1c
Content-Type: multipart/mixed; boundary=changeset_91c3d2

--changeset_91c3d2
Content-Type: application/http
Content-Transfer-Encoding: binary
Content-ID: 1

POST A_SalesOrder HTTP/1.1
Content-Type: application/json

{"SalesOrderType":"OR","SalesOrganization":"1010","DistributionChannel":"10","OrganizationDivision":"00","SoldToParty":"0000000001"}

--changeset_91c3d2
Content-Type: application/http
Content-Transfer-Encoding: binary
Content-ID: 2

MERGE A_SalesOrder('0000005678') HTTP/1.1
Content-Type: application/json
If-Match: W/"20261201093000"

{"SalesOrderType":"OR"}

--changeset_91c3d2--
--batch_6f2a1c--
```

SAP Gateway 문서에 따르면 changeset은 하나의 논리적 작업 단위(LUW)로 백엔드에 전달됩니다. 즉 하나의 changeset 안의 요청들은 함께 커밋되거나 함께 롤백되며, 데이터 프로바이더가 changeset 안에서 임의로 커밋·롤백을 하지 않도록 되어 있습니다. 이 특성은 장점이자 제약입니다.

- 서로 의존하는 변경(예: 헤더 생성과 아이템 추가)은 같은 changeset에 넣어야 한쪽만 반영되지 않습니다.
- 반대로 서로 독립적인 수백 건의 전표는 한 changeset에 넣지 말고 각각 별도 changeset으로 나눕니다. 한 건의 업무 오류로 전체가 롤백되고, 잠금 경합과 메모리 사용도 커집니다.
- batches를 너무 크게 만들면 게이트웨이와 백엔드의 처리 시간·타임아웃에 걸립니다. 실패한 파트의 상태 코드와 본문을 파싱해 재시도 대상만 추리는 처리가 필요합니다.
- OData 4.01은 `multipart/mixed` 외에 JSON 형식의 배치도 정의하지만, 대상 서비스와 게이트웨이 버전의 지원 여부를 먼저 확인해야 합니다.

Java에서 멀티파트 본문은 텍스트 블록으로 경계선과 `CRLF`를 맞춰 만들 수 있습니다.

```java
// 예시: V2 changeset 하나에 생성 요청 한 건을 담는다 (import 생략)
String batchId = UUID.randomUUID().toString();
String changesetId = UUID.randomUUID().toString();

String body = """
        --batch_%1$s\r
        Content-Type: application/http\r
        Content-Transfer-Encoding: binary\r
        \r
        GET A_SalesOrder('0000001234')?$select=SalesOrder,SalesOrderType HTTP/1.1\r
        Accept: application/json\r
        \r
        --batch_%1$s\r
        Content-Type: multipart/mixed; boundary=changeset_%2$s\r
        \r
        --changeset_%2$s\r
        Content-Type: application/http\r
        Content-Transfer-Encoding: binary\r
        Content-ID: 1\r
        \r
        POST A_SalesOrder HTTP/1.1\r
        Content-Type: application/json\r
        \r
        {"SalesOrderType":"OR","SalesOrganization":"1010","DistributionChannel":"10","OrganizationDivision":"00","SoldToParty":"0000000001"}\r
        \r
        --changeset_%2$s--\r
        --batch_%1$s--\r
        """.formatted(batchId, changesetId);

Mono<String> sendBatch(CsrfSession s, String body, String batchId) {
    return http.post()
            .uri(props.serviceRoot() + "$batch")
            .header("X-CSRF-Token", s.token)
            .header("Cookie", s.cookie)
            .contentType(MediaType.parseMediaType("multipart/mixed; boundary=batch_" + batchId))
            .accept(MediaType.parseMediaType("multipart/mixed"))
            .bodyValue(body)
            .retrieve()
            .bodyToMono(String.class);
}
```

응답의 경계 값은 요청과 다를 수 있으므로(예: `batchresponse_<guid>`), 응답 `Content-Type` 헤더에서 boundary를 추출해 파트를 나눠야 합니다. 각 파트의 첫 줄은 `HTTP/1.1 <상태 코드>`이고, 그 안의 JSON 본문에서 V2 에러 구조나 생성된 키를 꺼냅니다.

### 5.3 재시도와 멱등성 — 중복 전표를 만들지 않으려면

OData의 `POST`는 기본적으로 비멱등입니다. 여기서 가장 흔한 사고가 "타임아웃 = 실패"로 단정하고 재시도하는 것입니다. 요청은 SAP에 도착해 전표가 생성됐는데 응답만 유실된 경우, 같은 `POST`를 다시 보내면 전표가 두 장 생깁니다.

완화 방법은 세 가지를 함께 쓰는 것입니다.

1. SAP 쪽 업무 키로 중복을 확인합니다. 판매오더의 고객 참조 번호나 구매오더의 외부 문서번호처럼, 업무적으로 유일해야 하는 필드가 있으면 생성 전에 그 값으로 조회해 이미 있는지 봅니다. 모든 API에 이런 필드가 있는 것은 아니므로 서비스 문서에서 확인합니다.
2. 로컬 Outbox에 요청을 먼저 커밋하고 워커가 순서대로 전송합니다. 요청 ID(멱등성 키)와 전송 상태, SAP가 돌려준 키, 결과를 같은 테이블에 기록하면, 응답을 못 받은 요청도 "결과 미상" 상태로 남아 조회·대사로 흡수할 수 있습니다. 이 흐름은 [Transactional Outbox 패턴](https://find-marshmello.tistory.com/299)과 [멱등성 키(Idempotency-Key) API](https://find-marshmello.tistory.com/300) 글에서 자세히 다뤘습니다.
3. 생성 응답에서 받은 SAP 키(예: `SalesOrder`)를 저장해, 같은 요청 ID로 다시 처리할 때는 생성 대신 조회로 결과를 확인합니다.

재시도 정책도 쓰기와 읽기를 나눠야 합니다. 조회는 연결 오류와 5xx에 대해 지수 백오프로 자동 재시도해도 안전하지만, 쓰기는 "결과 미상"일 때 곧바로 재전송하지 말고 중복 확인(업무 키 조회 또는 이전 응답 기록 확인)을 거친 뒤에만 재시도합니다. 4xx는 요청을 고치지 않는 한 재시도해도 같은 결과이므로 재시도 대상이 아닙니다.

---

## 6. 에러 처리와 운영 — 상태 코드, 에러 본문, 장애 격리

### 6.1 SAP OData 에러 응답 읽기

SAP Gateway의 에러 본문은 V2와 V4에서 구조가 다릅니다. 바깥 메시지 하나만 읽고 넘어가면, 실제 원인이 담긴 필드별 상세 메시지를 놓칩니다.

V2의 에러 JSON은 `error.message.value`에 대표 메시지가 있고, `error.innererror.errordetails` 배열에 원인별 상세(`code`, `message`, `propertyref`/`target`, `severity`)가 들어 있습니다. `error.innererror.transactionid`는 게이트웨이의 에러 로그(`/IWFND/ERROR_LOG`)에서 같은 요청을 찾는 키입니다.

```json
{
  "error": {
    "code": "/IWBEP/CM_MGW_RT/020",
    "message": {
      "lang": "en",
      "value": "Resource not found for segment 'A_SalesOrderType'"
    },
    "innererror": {
      "transactionid": "AB004E5DA0010B6C2F605A449D13608D",
      "errordetails": [
        {
          "code": "ZMSG014",
          "message": "SoldToParty 0000009999 does not exist",
          "severity": "error",
          "propertyref": "SoldToParty",
          "target": ""
        }
      ]
    }
  }
}
```

V4의 에러 JSON은 `error.message`가 문자열이고 상세는 `error.details` 배열입니다. 두 버전을 모두 처리하는 파서를 어댑터 계층에 두면 클라이언트는 하나의 에러 모델만 보게 됩니다.

```java
// 예시: V2와 V4 에러 본문을 같은 형태로 변환한다 (import 생략)
@JsonIgnoreProperties(ignoreUnknown = true)
record SapV2Error(Err error) {
    @JsonIgnoreProperties(ignoreUnknown = true)
    record Err(String code, Msg message, Inner innererror) {}
    record Msg(String lang, String value) {}
    @JsonIgnoreProperties(ignoreUnknown = true)
    record Inner(String transactionid, List<Detail> errordetails) {}
    record Detail(String code, String message, String propertyref, String target, String severity) {}
}

@JsonIgnoreProperties(ignoreUnknown = true)
record SapV4Error(Err error) {
    @JsonIgnoreProperties(ignoreUnknown = true)
    record Err(String code, String message, List<Detail> details) {}
    record Detail(String code, String message, String target) {}
}
```

성공 응답에도 `sap-message` 응답 헤더로 경고나 정보 메시지가 실려 올 수 있습니다. 대부분의 HTTP 클라이언트는 성공 응답의 본문만 보므로, 이 헤더를 로그로 남겨 두면 "성공했지만 일부만 반영됨" 같은 상황을 추적할 수 있습니다.

### 6.2 상태 코드별 의미와 대응

| 상태 코드 | 대표 의미 | 클라이언트 대응 |
|---|---|---|
| 400 Bad Request | 입력 형식 오류, 업무 검증 실패 | `errordetails` 전체를 읽어 필드별로 사용자에게 전달, 재시도 금지 |
| 401 Unauthorized | 인증 실패, 토큰 만료 | 토큰 재발급. 반복되면 자격 증명·통신 사용자 확인 |
| 403 Forbidden | CSRF 토큰 실패 또는 권한 없음 | `X-CSRF-Token` 헤더로 CSRF 여부 판별해 1회 재발급·재시도, 아니면 통신 시나리오·권한 확인 |
| 404 Not Found | 경로·키 오류, 비활성 서비스, `sap-client` 불일치 | 서비스 활성화 상태·클라이언트·키 값 확인 |
| 405 Method Not Allowed | 해당 엔티티가 메서드를 지원하지 않음 | `$metadata`의 지원 동작 확인 |
| 409 Conflict | 동시 수정·잠금 충돌 | 최신 데이터 재조회 후 재시도 또는 사용자에게 충돌 안내 |
| 412 Precondition Failed | `If-Match` ETag 불일치 | 엔티티 재조회, 최신 ETag로 재시도 |
| 428 Precondition Required | ETag 없이 수정 시도 | ETag를 붙여 요청 |
| 500 Internal Server Error | 백엔드 처리 오류 | `transactionid`로 `/IWFND/ERROR_LOG`, `ST22` 확인, 재시도는 신중히 |
| 502 / 503 / 504 | 게이트웨이·네트워크·가용성 문제 | 지수 백오프로 제한 재시도, 읽기만 자동 재시도 |
| 429 Too Many Requests | 요청 제한 | `Retry-After`가 있으면 그 시간만큼 대기 후 재시도 |

### 6.3 재시도, 서킷 브레이커, 벌크헤드

ERP 연동에서 자주 생기는 장애는 SAP가 느려지거나 잠깐 응답하지 않을 때 우리 서비스의 스레드와 커넥션이 전부 묶이는 것입니다. 재시도만으로는 이 상황을 막기 어렵습니다.

- 연결 타임아웃과 응답 타임아웃을 분리합니다. 응답 타임아웃은 짧게 두고, 오래 걸리는 추출은 비동기 작업으로 돌립니다.
- 연결 오류와 5xx에만 지수 백오프와 지터를 적용해 최대 3회 정도 재시도합니다. 여러 인스턴스가 같은 순간에 재시도하지 않도록 지터를 꼭 넣습니다.
- 서킷 브레이커로 실패율이 임계치를 넘으면 일정 시간 호출을 차단해, ERP 장애가 우리 서비스의 연쇄 장애로 번지지 않게 합니다.
- SAP 호출 전용 커넥션 풀과 스레드 풀(벌크헤드)을 다른 외부 호출과 분리해, SAP 지연이 전체 기능을 멈추지 않게 합니다.

```java
// 예시: 읽기 호출에만 적용하는 재시도 정책 (import 생략)
RetryBackoffSpec retrySpec = Retry.backoff(3, Duration.ofSeconds(1))
        .maxBackoff(Duration.ofSeconds(8))
        .jitter(0.5)
        .filter(ex -> ex instanceof WebClientRequestException
                || (ex instanceof WebClientResponseException w && w.getStatusCode().is5xxServerError()));

Mono<BusinessPartner> readPartner(String id) {
    return http.get()
            .uri(props.serviceRoot() + "A_BusinessPartner('{id}')?$select=BusinessPartner,BusinessPartnerName", id)
            .accept(MediaType.APPLICATION_JSON)
            .retrieve()
            .bodyToMono(V2Entity.class)
            .mapNotNull(V2Entity::d)
            .retryWhen(retrySpec);
}
```

### 6.4 관측성과 감사 로그

OData 호출마다 서비스 이름, 엔티티셋, 메서드, HTTP 상태 코드, 지연 시간, SAP `transactionid`, 우리 쪽 상관관계 ID(traceId)를 남깁니다. 추적 컨텍스트 전파는 [OpenTelemetry 분산 추적](https://find-marshmello.tistory.com/301) 글의 방식과 같이 HTTP 헤더로 넘기면, 우리 서비스의 트레이스와 SAP 에러 로그를 `transactionid`로 이어 볼 수 있습니다.

로그에는 사업파트너 이름, 금액, 계좌 같은 민감 정보가 그대로 남지 않도록 마스킹 정책을 적용합니다. 토큰, 쿠키, 인증 헤더, CSRF 토큰은 절대 로그에 남기지 않습니다.

알림은 401·403의 급증(자격 증명 만료·권한 변경 신호), 5xx 비율, p95 지연, 서킷 브레이커 열림을 대상으로 겁니다. 400 계열 업무 오류는 알림보다는 실패 큐와 대시보드로 다루는 편이 낫습니다.

---

## 7. 레거시 ERP와 클라우드를 잇는 아키텍처 패턴

### 7.1 직접 호출은 언제까지 괜찮은가

사내 백오피스가 같은 사내망의 SAP Gateway를 직접 호출하는 구조는 지연 시간이 짧고 단순해서, 읽기 위주의 작은 기능에는 잘 맞습니다. 문제는 호출자가 늘어날 때입니다. 클라이언트마다 CSRF·토큰·재시도·에러 파싱이 중복되고, SAP가 느려지면 모든 호출자의 스레드가 함께 묶입니다.

### 7.2 어댑터(부패 방지 계층) 패턴

사내 백엔드 안에 SAP 어댑터 모듈을 두고, OData V2/V4의 응답 포장, CSRF, 페이징, 에러 변환을 그 안에 가둔 뒤 사내 도메인에 맞는 REST API로 노출합니다.

- 클라이언트는 SAP 스키마(`d.results`, `__metadata`)를 몰라도 됩니다.
- SAP 서비스가 바뀌거나 V2에서 V4로 옮겨갈 때 수정 범위가 어댑터 안으로 제한됩니다.
- 캐시, 요청 제한, 감사 로그, 서킷 브레이커를 한 곳에서 적용할 수 있습니다.
- 단점은 계층이 하나 늘고, 새 SAP 필드가 필요할 때 어댑터 매핑도 같이 고쳐야 한다는 점입니다.

### 7.3 iPaaS와 Cloud Connector — 클라우드에서 사내 ERP로

클라우드 서비스가 사내 SAP를 호출해야 한다면 ERP를 인터넷에 열지 말고 SAP Cloud Connector로 사내망에 역방향 터널을 만들고 SAP BTP Integration Suite(Cloud Integration, 구 CPI)에서 OData 어댑터로 호출하는 구성이 표준적입니다. Cloud Connector의 접근 제어 목록에는 꼭 필요한 호스트·경로·HTTP 메서드만 허용합니다.

| 항목 | 직접 동기 호출 | 어댑터 서비스 | iPaaS(CPI + Cloud Connector) | 비동기 아웃박스 워커 |
|---|---|---|---|---|
| 적합한 상황 | 사내망, 소규모 읽기 | 사내 여러 클라이언트, 도메인 모델 분리 | 클라우드에서 사내 SAP 접근, 매핑·모니터링 필요 | 쓰기가 많고 한 번만 처리되어야 함 |
| 결합도 | 높음(SAP 스키마 노출) | 낮음 | 중간(플로우에 로직이 들어감) | 낮음 |
| 장애 전파 | ERP 지연이 그대로 전파 | 어댑터에서 격리 가능 | 플랫폼 모니터링·재시도 제공 | 큐로 지연 흡수 |
| 주의점 | 인증·재시도 중복 | 계층 추가, 매핑 유지보수 | 라이선스·처리량 비용, 벤더 종속 | 결과 조회·재처리 UI 필요 |

### 7.4 비동기 아웃박스 — 전표처럼 "한 번만" 처리되어야 하는 쓰기

사용자 요청을 기다리는 동안 SAP에 직접 쓰지 않고, 요청을 Outbox 테이블에 커밋한 뒤 `202 Accepted`와 추적 ID를 돌려주고, 워커가 SAP에 전송하는 패턴입니다. 이 블로그의 [SAP ERP 연동을 위한 비동기 전표 처리 시스템](https://find-marshmello.tistory.com/110)에서 Kafka와 SSE로 이 흐름을 구성했고, [Transactional Outbox 패턴](https://find-marshmello.tistory.com/299)과 [멱등성 키 API](https://find-marshmello.tistory.com/300)에서 DB 커밋과 발행 사이의 유실, 재시도 중복을 막는 방법을 다뤘습니다.

SAP 연동에 이 패턴을 적용할 때 추가로 신경 쓸 점은 다음과 같습니다.

- 워커는 요청 ID 단위로 상태(대기·전송 중·성공·실패·결과 미상)를 남기고, 결과 미상은 조회·대사로 확정합니다.
- 성공 후에는 SAP 키(전표번호, 오더번호)를 저장해 사용자 화면과 감사 로그에 씁니다.
- 업무 오류(400)와 시스템 오류(5xx·네트워크)를 분리해, 업무 오류는 재시도하지 않고 담당자 확인 큐로 보냅니다.
- 상태 조회는 폴링 또는 SSE로 제공합니다.

### 7.5 이벤트 — 폴링 부하를 줄이는 선택지

S/4HANA Cloud는 판매오더 변경 같은 비즈니스 이벤트를 SAP BTP의 이벤트 인프라(Event Mesh, Advanced Event Mesh 등)로 내보낼 수 있습니다. 변경이 생길 때만 받으면 타임스탬프 폴링의 부하를 줄일 수 있습니다.

다만 이벤트 전달은 최소 한 번(at-least-once) 전달을 가정해야 하므로 소비자는 멱등하게 만들어야 하고, 이벤트가 유실되거나 순서가 바뀔 수 있는 상황을 대비해 보정용 증분 폴링을 함께 두는 경우가 많습니다. 이벤트만으로 정합성을 보장하려 하기보다, 이벤트는 "빨리 알려 주는 신호", 폴링은 "누락을 메우는 안전망"으로 역할을 나누는 편이 운영하기 쉽습니다.

### 7.6 도입 전 체크리스트

- 대상 API가 SAP가 릴리스한 API(공식 문서에 있는 API)인지, 통신 시나리오·권한은 최소 권한인지 확인했는가
- V2인지 V4인지, `$metadata`에서 엔티티·필드·내비게이션 이름과 지원 동작을 확인했는가
- 쓰려는 쿼리 옵션(`$filter`, `$orderby`, `$top`, `$skip`, `$skiptoken`)을 그 서비스가 실제로 처리하는가
- 인증 방식(통신 사용자 Basic, OAuth 2.0), 토큰 수명·갱신, `sap-client`, CSRF 토큰·세션 쿠키 처리가 구현됐는가
- 페이징은 next link를 따르는가, 페이지 크기와 타임아웃이 게이트웨이 한도 안인가
- 쓰기 요청의 중복 방지(업무 키 확인, 아웃박스, 멱등성 키)와 ETag(`If-Match`) 처리가 있는가
- 재시도·서킷 브레이커·벌크헤드·알림이 구성됐는가
- 감사 로그, `transactionid` 보관, 민감 정보 마스킹이 적용됐는가
- 네트워크 경로(사내망·VPN·Cloud Connector), IP 허용목록, TLS 설정이 문서화됐는가

---

## 8. 정리

- SAP가 HTTP로 노출하는 API의 상당수는 OData이며, V2와 V4는 응답 포장(`d.results` vs `value`), 개수·다음 페이지(`$inlinecount`/`__next` vs `$count`/`@odata.nextLink`), 날짜 리터럴과 부분 수정 메서드가 서로 다릅니다.
- `$filter`, `$orderby`, `$top`, `$skip`, `$inlinecount`, `$skiptoken`은 SAP Gateway에서 데이터 프로바이더 구현이 필요한 옵션입니다. 붙였다고 동작한다고 가정하지 말고 응답으로 확인해야 합니다.
- 변경 요청과 `$batch`에는 CSRF 토큰과 세션 쿠키가 필요하고, 토큰은 세션에 묶여 있습니다. 403이 나면 토큰과 세션을 새로 받아 한 번만 재시도하고, 멀티 인스턴스에서는 세션 고정이나 인스턴스별 세션 관리가 필요합니다.
- 조회는 next link를 따라가는 서버 드리븐 페이징과 `$select`로 범위를 줄이고, 증분 수집은 `ge` 필터와 멱등 업서트, 데이터와 체크포인트의 원자적 커밋으로 경계 중복을 다룹니다.
- 쓰기는 `POST`가 비멱등이라는 점이 핵심입니다. 타임아웃을 실패로 단정하고 재시도하면 중복 전표가 생기므로, 업무 키 확인과 아웃박스·멱등성 키, 결과 대사로 "한 번만"을 보장합니다.
- 레거시 ERP는 인터넷에 직접 열지 않고 어댑터·iPaaS·Cloud Connector·아웃박스 워커로 경계를 나눕니다. 장애가 났을 때는 SAP `transactionid`와 에러 로그로 원인을 찾습니다.

## 참고 문서

- SAP Help Portal — SAP Gateway Foundation: OData Query Options: `https://help.sap.com/docs/abap_platform/68bf513362174d54b58cddec28794093/30116c10d4ff42908d4a4ad023b77634.html`
- SAP Help Portal — SAP Gateway Foundation: OData Request System Query Options: `https://help.sap.com/docs/abap_platform/68bf513362174d54b58cddec28794093/64efa736927c4850aea8e9c2683df6cf.html`
- SAP Help Portal — SAP Gateway Foundation: $batch Processing: `https://help.sap.com/docs/PRODUCT_ID/68bf513362174d54b58cddec28794093/94a126519eff236ee10000000a445394.html`
- SAP Help Portal — Cross-Site Request Forgery Protection: `https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/b3/5c22518bc72214e10000000a44176d/content.htm`
- SAP Help Portal — Protecting CSRF Tokens: `https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/7e/ba3e8e1ba8423f9b7d9e4fd38f150f/content.htm`
- SAP Help Portal — OData in SAP Gateway Feature Overview: `https://help.sap.com/doc/saphelp_nw75/7.5.5/en-US/97/422751c639276ee10000000a445394/content.htm`
- SAP Help Portal — SAP S/4HANA Cloud: Communication Arrangement: `https://help.sap.com/docs/PRODUCT_ID/4316f97a90ff48948fb7f212ecabf964/b6620969de1e49a3921db3d720a41d42.html`
- SAP Help Portal — External API: Creating a Communication Arrangement: `https://help.sap.com/docs/SAP_S4HANA_CLOUD/0f69f8fb28ac4bf48d2b57b9637e81fa/7855f3f364974887ad93d8647fbf0ee2.html`
- OData — Batch Processing (OData Version 2.0): `https://www.odata.org/documentation/odata-version-2-0/batch-processing/`
- OData — OData Version 4.01 Specification (OASIS Standard): `https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html`
- SAP Cloud SDK — CSRF Fetching: `https://sap.github.io/cloud-sdk/docs/js/features/connectivity/csrf`
- SAP Cloud SDK — Server-Driven Paging (OData V4 client): `https://github.com/SAP/cloud-sdk/blob/main/docs-java/features/odata/v4-client.mdx`
- SAP Business Accelerator Hub: `https://api.sap.com/`

---

SAP, OData, SAPGateway, ERP연동, RESTAPI, CSRF, SpringBoot
