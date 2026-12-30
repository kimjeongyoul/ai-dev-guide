# [보안 심화] HTTP 요청 밀수(Request Smuggling) — CL.TE·TE.CL 파서 불일치와 앞단 우회 방어 체크리스트

사용자 요청은 CDN, 로드 밸런서, 리버스 프록시 같은 앞단을 거쳐 백엔드(WAS)로 전달됩니다. 앞단과 백엔드는 성능을 위해 같은 TCP 연결을 재사용하며 여러 HTTP 요청을 연달아 주고받는데, 이때 두 구성요소가 "요청 하나가 어디서 끝나는지"를 서로 다르게 해석하면 공격자가 만든 요청의 남은 바이트가 다음 요청의 앞머리에 붙어 버립니다. 이것이 HTTP 요청 밀수(Request Smuggling, HTTP Desync)이며, CWE-444(HTTP 요청의 부적절한 해석 불일치)로 분류됩니다.

피해는 단순한 오류 응답에 그치지 않습니다. 앞단에서만 걸어 둔 경로 기반 인증이나 WAF 규칙을 우회해 관리자 경로에 도달할 수 있고, 연결을 공유하는 다른 사용자의 요청(세션 토큰 포함)을 탈취하거나, 응답 큐를 오염시켜 임의의 응답을 다른 사용자에게 돌려줄 수 있습니다. 캐시를 공유하는 구조라면 캐시 오염으로 번지고, 반사 XSS와 결합하면 피해자가 아무 링크도 누르지 않았는데 스크립트가 실행되기도 합니다.

본 아티클에서는 RFC 9112(HTTP/1.1)와 RFC 9113(HTTP/2)이 정한 메시지 경계 규칙을 출발점으로, CL.TE·TE.CL·TE.TE·CL.0·H2.CL·H2.TE 같은 변형의 원리, 실제 피해 시나리오와 공개된 CVE 사례, Nginx·Spring Boot(Tomcat)에서의 설정 예제, 그리고 실무 검증 체크리스트를 분석합니다.

이 글의 근거는 RFC 9112(2022-06), RFC 9113(2022-06), OWASP HTTP Request Smuggling Prevention Cheat Sheet, OWASP WSTG 최신판의 HTTP Request Smuggling 항목, PortSwigger Web Security Academy와 PortSwigger Research, NVD의 CVE 기록, Nginx 공식 CHANGES, Apache Tomcat 10.1 문서이며 2026-12-31 기준으로 확인했습니다. 필자가 실제 프록시–백엔드 조합을 띄워 밀수 공격을 재현하거나 자동 스캐너로 스캔한 결과는 아니고, 예제 요청의 Content-Length와 청크 크기는 CRLF를 포함해 손으로 계산한 값입니다. 제품별 기본값과 설정 이름은 버전에 따라 달라지므로 운영 중인 버전의 공식 문서를 다시 확인해야 합니다.

---

## 1. 요청의 끝을 정하는 두 개의 자 — Content-Length와 Transfer-Encoding

### 1.1 Content-Length: 본문 길이를 바이트로 적는다

HTTP/1.1 요청 본문의 길이는 `Content-Length` 헤더의 십진수 값으로 정할 수 있습니다. 예를 들어 `Content-Length: 11`이면 헤더 섹션을 끝내는 빈 줄 다음부터 정확히 11바이트를 본문으로 읽고, 그 다음부터는 새 요청이 시작된다고 봅니다. 단순하고 분명한 방식이지만, 길이를 미리 알 수 없는 스트리밍 요청에는 쓸 수 없습니다.

### 1.2 Transfer-Encoding: 청크 단위로 길이를 반복해서 적는다

`Transfer-Encoding: chunked`는 본문을 여러 청크로 쪼개 보내는 전송 인코딩입니다. 청크 하나는 "16진수 청크 크기 + CRLF + 데이터 + CRLF" 형태이고, 크기가 0인 마지막 청크(필요하면 trailer 섹션) 뒤의 빈 줄로 본문이 끝납니다. 수신자는 청크 크기를 하나씩 읽어 가며 어디까지가 본문인지 판단합니다. RFC 9112 §6.1은 모든 수신자가 chunked를 해석할 수 있어야 한다고 정하며, chunked를 두 번 겹쳐 적용하는 것도 금지합니다.

### 1.3 RFC 9112가 정한 우선순위와 오류 처리

두 헤더가 함께 있거나 형식이 깨졌을 때 RFC 9112 §6.3이 정한 판정 순서는 다음과 같습니다. 밀수는 바로 이 규칙을 어느 한쪽 구성요소가 제대로 구현하지 않았거나, 허용되는 재량을 서로 다르게 행사할 때 생깁니다.

| 상황 | RFC 9112 규칙 | 비고 |
|---|---|---|
| Transfer-Encoding과 Content-Length가 모두 있음 | Transfer-Encoding이 Content-Length를 덮는다. 밀수·응답 분할 시도일 수 있으므로 오류로 취급하는 것이 바람직하다. 중간자가 굳이 전달하려면 받은 Content-Length를 먼저 제거하고 Transfer-Encoding으로 처리해야 하며, 응답 후 연결을 닫아야 한다 | §6.3 3번, §6.1 |
| Transfer-Encoding이 있는데 chunked가 마지막 인코딩이 아님 | 요청이면 400 Bad Request로 응답하고 연결을 닫아야 한다(MUST) | §6.3 4번 |
| Content-Length 값이 무효(숫자 아님, 서로 다른 값의 나열 등) | 복구 불가능한 오류로 취급하고 요청이면 400 후 연결 종료. 같은 값만 쉼표로 나열된 경우에만 단일 값으로 처리 가능 | §6.3 5번 |
| Transfer-Encoding 없이 유효한 Content-Length만 있음 | 그 값이 본문 길이 | §6.3 6번 |
| 둘 다 없음 | 요청 본문 길이는 0 | §6.3 7번 |
| 헤더 이름과 콜론 사이에 공백(`Transfer-Encoding : chunked`) | 서버는 400으로 거부해야 한다(MUST) | §5.1 |
| obs-fold(접힌 헤더 줄) | 요청이면 400으로 거부하거나 SP로 치환 | §5.2 |
| 줄바꿈 | 줄 끝은 CRLF가 원칙이지만 수신자는 앞에 CR이 있는 단독 LF를 줄 끝으로 인정할 수 있다(MAY). 송신자는 bare CR을 보내면 안 된다 | §2.2 |
| 모르는 transfer coding | 501 Not Implemented로 응답하는 것이 좋다(SHOULD) | §6.1 |
| HTTP/1.0 메시지에 Transfer-Encoding | Content-Length가 있어도 프레이밍이 결함 있는 것으로 보고 처리 후 연결을 닫아야 한다 | §6.1 |

표에서 "MAY", "SHOULD"처럼 재량이 남는 부분이 핵심입니다. RFC는 단독 LF를 줄 끝으로 받아들여도 된다고 허용하고, 두 헤더가 함께 있을 때 거부하거나 Transfer-Encoding으로 처리한 뒤 연결을 닫는 것 중 선택을 허용합니다. 앞단은 거부하고 백엔드는 관대하게 처리하거나, 그 반대라면 같은 바이트 열이 서로 다른 요청 경계로 잘립니다.

---

## 2. 밀수는 왜 성립하는가 — 연결 재사용과 응답 순서

### 2.1 지속 연결과 파이프라이닝

HTTP/1.1은 기본이 지속 연결(persistent connection)입니다. RFC 9112 §9.3은 "서버는 요청 본문 전체를 읽거나, 응답을 보낸 뒤 연결을 닫아야 한다. 그렇지 않으면 지속 연결에 남은 데이터가 다음 요청으로 오해된다"고 명시합니다. 같은 절은 클라이언트가 응답을 기다리지 않고 여러 요청을 연달아 보내는 파이프라이닝도 허용하며(§9.3.2), 서버는 받은 순서대로 응답을 내보내야 한다고 정합니다.

프록시와 백엔드 사이의 연결도 마찬가지입니다. 앞단은 클라이언트 요청 N개를 백엔드와의 하나의 연결에 실어 보내고, 백엔드는 그 연결을 읽어가며 "여기까지가 요청 1, 여기부터 요청 2"를 스스로 판단합니다. 앞단이 계산한 경계와 백엔드가 계산한 경계가 1바이트라도 어긋나면, 남은 바이트는 버려지지 않고 다음 요청의 시작 부분으로 붙습니다.

### 2.2 남은 바이트가 다음 요청의 앞머리가 된다

예를 들어 앞단은 Content-Length를 믿어 요청 하나를 통째로 넘겼는데, 백엔드는 Transfer-Encoding을 믿어 본문이 그 지점에서 끝났다고 판단하면, 앞단이 넘긴 요청의 뒤쪽 조각이 백엔드의 버퍼에 남습니다. 백엔드는 그 조각을 새 요청의 시작으로 읽습니다. 공격자가 그 조각의 첫 줄을 `GET /admin HTTP/1.1`처럼 만들면, 앞단은 `/home`으로만 요청이 갔다고 믿지만 백엔드는 `/admin` 요청을 처리합니다.

이 조각은 그 연결을 다음에 사용하는 사람의 요청 앞에 붙기 때문에, 피해자는 같은 조직의 다른 사용자일 수도 있고 전혀 모르는 외부 사용자일 수도 있습니다. 연결을 공유하는 순간 공격의 영향 범위는 공격자 자신을 넘어섭니다.

---

## 3. 고전 3종 변형 — CL.TE, TE.CL, TE.TE

PortSwigger Web Security Academy는 고전적인 변형을 앞단과 백엔드가 각각 어떤 헤더를 채택하는지로 나눕니다. 아래 예제 요청은 해당 문서의 예시를 그대로 옮긴 것이며, 실제 전송 시 모든 줄 끝은 CRLF입니다.

### 3.1 CL.TE — 앞단은 Content-Length, 백엔드는 Transfer-Encoding

```text
POST / HTTP/1.1
Host: vulnerable-website.com
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
```

앞단은 Content-Length 13을 믿습니다. 본문은 `0`, 빈 줄, `SMUGGLED`까지 합쳐 13바이트(1+2+2+8)이므로 앞단은 요청 전체를 백엔드로 넘기고 요청이 끝났다고 생각합니다. 백엔드는 Transfer-Encoding을 믿어 본문을 chunked로 읽습니다. 첫 청크 크기가 `0`이므로 본문은 거기서 끝나고, 뒤에 남은 `SMUGGLED`는 다음 요청의 시작으로 남습니다. 백엔드는 이 `SMUGGLED`를 다음 요청의 메서드 부분으로 읽다가 오류를 내거나, 공격자가 조각을 완성해 두면 그 조각을 하나의 요청으로 처리합니다.

### 3.2 TE.CL — 앞단은 Transfer-Encoding, 백엔드는 Content-Length

```text
POST / HTTP/1.1
Host: vulnerable-website.com
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0

```

앞단은 Transfer-Encoding을 믿어 chunked 본문을 끝까지 읽습니다. 8바이트 청크 `SMUGGLED`를 읽고, 청크 크기 `0` 뒤의 빈 줄에서 본문이 끝났다고 판단해 백엔드로 넘깁니다. 백엔드는 Content-Length 3을 믿어 본문을 `8\r\n` 세 바이트만 읽고 요청이 끝났다고 판단합니다. 그 뒤에 남은 `SMUGGLED`부터가 다음 요청의 시작이 됩니다. PortSwigger 문서는 이 예시를 Burp Repeater로 보낼 때 "Update Content-Length" 옵션을 끄고, 마지막 `0` 뒤에 CRLF 두 번을 붙이라고 안내합니다. 바이트 하나 차이로 결과가 달라지기 때문입니다.

### 3.3 TE.TE — 둘 다 Transfer-Encoding을 지원하지만 한쪽만 인식하게 만든다

앞단과 백엔드가 모두 Transfer-Encoding을 지원하더라도, 헤더 표기를 살짝 비틀어 한쪽만 이를 인식하게 만들 수 있습니다. PortSwigger가 제시하는 난독화의 예는 다음과 같습니다.

- `Transfer-Encoding: xchunked` (알 수 없는 coding 이름으로 간주하게 함)
- `Transfer-Encoding : chunked` (콜론 앞 공백)
- `Transfer-Encoding: chunked`와 `Transfer-Encoding: x` 중복
- `Transfer-Encoding:` 뒤 탭(tab) + `chunked`
- 헤더 이름 앞에 공백을 붙인 ` Transfer-Encoding: chunked`
- `X: X` 다음 줄에 단독 LF로 `Transfer-Encoding: chunked`를 이어 붙임
- 위 형태들의 조합

어느 쪽이 이 헤더를 무시하게 되느냐에 따라 공격의 나머지 형태는 CL.TE 또는 TE.CL과 같아집니다. RFC 9112 §5.1이 콜론 앞 공백을 400으로 거부하라고 MUST로 정하고, §5.2가 obs-fold를 거부하거나 치환하도록 정한 이유가 바로 이 난독화를 막기 위해서입니다. 하지만 수년 전에 만들어진 WAS나 라이브러리, 혹은 설정을 잘못 건드린 프록시는 여전히 이를 관대하게 받아들이는 경우가 있습니다.

---

## 4. 최신 변형 — HTTP/2 다운그레이드, CL.0, 그리고 프로토콜 전환

### 4.1 HTTP/2는 종단 간이면 안전하지만, 다운그레이드가 문제다

HTTP/2는 요청을 프레임으로 나누고 각 프레임에 길이 필드를 두므로, 프론트와 백엔드가 HTTP/2로만 통신하면 고전적인 CL/TE 밀수가 성립할 여지가 없습니다. 문제는 많은 사이트가 클라이언트와는 HTTP/2로 통신하면서 백엔드와는 HTTP/1.1만 지원하는 경우입니다. 이때 앞단 프록시는 HTTP/2 요청을 HTTP/1.1 문법으로 다시 써서 백엔드로 보내는데, 이 과정을 HTTP/2 다운그레이드라고 합니다.

### 4.2 H2.CL — HTTP/2의 content-length를 그대로 신뢰하는 경우

HTTP/2 요청에는 원래 `content-length` 헤더가 없어도 됩니다. 프레임 길이로 본문 길이를 알 수 있기 때문입니다. 반대로 클라이언트가 `content-length` 헤더를 직접 넣을 수도 있는데, RFC 9113 §8.1.1은 이 값이 DATA 프레임 길이의 합과 다르면 메시지를 malformed로 다뤄야 한다고 정합니다. 다운그레이드 과정에서 앞단이 이 검증을 하지 않고 클라이언트가 넣은 `content-length` 값을 그대로 HTTP/1.1 요청에 옮기면, 앞단은 프레임 길이로 요청이 끝났다고 보고 넘기지만 백엔드는 더 짧은 Content-Length를 믿어 요청을 일찍 끊습니다. 그 뒤 남은 데이터가 다음 요청의 앞머리가 됩니다. PortSwigger는 이를 H2.CL이라고 부릅니다.

### 4.3 H2.TE — HTTP/2 요청에 transfer-encoding을 심는 경우

HTTP/2 사양은 `Connection`, `Transfer-Encoding` 같은 연결별 헤더를 금지하고, `TE` 헤더는 값이 `trailers` 하나일 때만 허용합니다(RFC 9113 §8.2.2). 그런데 앞단이 HTTP/2 요청에서 `transfer-encoding: chunked` 헤더를 걸러내지 않고 HTTP/1.1로 옮기면, 백엔드는 그 헤더를 보고 chunked로 본문을 해석합니다. 그래서 H2.TE 밀수가 성립합니다.

### 4.4 헤더 값 안의 CRLF — HTTP/2 요청 분할

HTTP/2는 이진 프레임이라 헤더 값 안의 CR/LF가 프레임 경계를 깨뜨리지 않습니다. 클라이언트가 헤더 값에 `\r\n`을 넣어 보낼 수 있고, 앞단이 이를 검증하지 않은 채 HTTP/1.1로 다운그레이드하면서 헤더 값 안의 CRLF가 그대로 나오면, 백엔드는 그 지점을 헤더 줄의 끝으로 읽어 그 뒤를 새 헤더 또는 새 요청으로 해석합니다. RFC 9113 §8.2.1은 필드 값에 NUL, LF, CR이 있으면 malformed로 다뤄야 한다고 정하고, 필드 이름에는 콜론, 대문자, 0x00~0x20, 0x7F~0xFF 문자가 있으면 안 된다고 최소 검증 규칙을 정합니다. 이유는 문서에도 적혀 있듯 HTTP/1.1로 전달될 때 밀수로 이어질 수 있기 때문입니다.

### 4.5 CL.0 — 백엔드가 본문을 무시하는 엔드포인트

CL.0은 Transfer-Encoding을 쓰지 않고도 성립하는 변형입니다. 정적 파일, 리다이렉트, 헬스 체크처럼 원래 본문을 기대하지 않는 엔드포인트에 대해 백엔드가 Content-Length를 읽지 않고 본문을 그냥 버리는 경우가 있습니다. 이는 Content-Length를 0으로 보는 것과 같습니다. 앞단은 Content-Length를 정상적으로 읽어 요청이 끝났다고 판단하지만, 백엔드는 본문을 읽지 않고 지나가 버려서 그 본문이 다음 요청의 시작으로 남습니다.

PortSwigger Research(James Kettle, 2022)는 이 변형이 아무 난독화도 없는 스펙 준수 요청으로 성립하고, 브라우저의 fetch()로도 유발할 수 있다고 보고했습니다. 연구에서는 AWS ALB가 본문도 Content-Length도 없는 HTTP/2 요청을 HTTP/1.1로 다운그레이드하면서 `Transfer-Encoding: chunked`를 스스로 붙이는 문제도 공개됐으며, AWS는 5일 만에 수정했다고 합니다.

### 4.6 H2C 전환과 응답 큐 오염

HTTP/1.1 요청에 `Upgrade: h2c` 헤더를 붙여 평문 HTTP/2로 전환하는 경로도 OWASP WSTG 최신판이 다루는 공격면입니다. 전환 과정에서 앞단과 백엔드가 같은 연결의 파싱 상태를 서로 다르게 보게 되면 밀수의 빌미가 됩니다.

밀수가 성립하면 그다음은 활용 단계입니다. PortSwigger는 응답 큐 오염(response queue poisoning)과 요청 터널링(request tunnelling)을 별도 연구로 정리했습니다. 백엔드의 응답 큐를 어긋나게 만들어 다른 사용자 요청의 응답을 공격자가 받거나, 공격자가 심은 요청의 응답을 다른 사용자가 받게 하는 방식입니다. 연결 재사용이 없는 구조에서도 터널링으로 일부 공격이 가능하다고 알려져 있습니다.

---

## 5. 실제 피해 시나리오와 공개 CVE 사례

### 5.1 앞단에서만 걸어 둔 접근 통제 우회

앞단 프록시가 `/home`은 허용하고 `/admin`은 거부하는 식의 경로 기반 통제를 한다고 가정합시다. 공격자가 `/home`으로 보낸 요청의 남은 조각에 `GET /admin HTTP/1.1`을 심으면, 앞단은 허용된 `/home` 요청 두 개로 보고 넘기지만 백엔드는 `/admin` 요청을 처리합니다. 백엔드는 앞단이 허용했으니 이미 검증을 통과한 요청이라고 믿기 때문입니다. 인증을 프록시나 WAF에만 맡기고 백엔드 애플리케이션에서 다시 확인하지 않는 구조일수록 위험합니다.

### 5.2 다른 사용자의 요청과 세션 토큰 탈취

PortSwigger가 소개하는 전형적인 예는 댓글 등 텍스트를 저장하고 다시 읽을 수 있는 기능을 이용하는 것입니다. 공격자가 마지막 파라미터의 Content-Length를 실제보다 크게 잡아 밀수하면, 백엔드는 그 요청을 처리하다가 바로 뒤에 들어오는 다른 사용자의 요청 바이트를 그 파라미터 값의 일부로 읽습니다. 그 결과 피해자의 요청 첫 부분에 Cookie 헤더가 그대로 저장되어 공격자가 댓글을 읽는 것만으로 세션 토큰을 얻을 수 있습니다.

### 5.3 반사 XSS, 캐시 오염, 오픈 리다이렉트

밀수한 요청에 XSS 페이로드를 실어 두면, 그 연결로 다음에 들어오는 사용자 요청의 응답에 페이로드가 반사됩니다. 피해자는 링크를 누를 필요 없이 접속만으로 스크립트를 실행하게 됩니다. 공유 캐시가 응답을 캐시하면 오염된 응답이 다른 사용자에게 전파되고, 온사이트 리다이렉트를 오픈 리다이렉트로 바꾸는 데도 쓰입니다.

### 5.4 응답 큐 오염을 통한 계정 탈취

기존 연결의 요청-응답 대응을 어긋나게 만들면 공격자는 자신의 요청에 대한 응답으로 다른 사용자의 응답(로그인 후 페이지, 개인 정보, 세션 토큰)을 받을 수 있습니다. 웹사이트 전체를 장악할 수 있는 수준의 피해로 이어질 수 있다고 PortSwigger는 설명합니다.

### 5.5 공개된 CVE 기록

HTTP 요청 밀수는 특정 제품의 구현 결함이나 설정 결함으로 여러 차례 CVE로 기록되었습니다. NVD 기록을 요약하면 다음과 같습니다.

| CVE | 대상 | 원인(요약) | 공개 시점 |
|---|---|---|---|
| CVE-2023-25690 | Apache HTTP Server 2.4.0~2.4.55 (mod_proxy) | RewriteRule·ProxyPassMatch가 사용자 요청-타겟 일부를 그대로 프록시 요청-타겟에 다시 조립해 요청 분할·밀수 가능 | 2023-03 |
| CVE-2022-32213 | Node.js llhttp < 14.20.1, < 16.17.1, < 18.9.1 | Transfer-Encoding 헤더를 올바르게 파싱·검증하지 못해 밀수 가능 | 2022-07 |
| CVE-2022-32214 | 같음 | 요청 구분에 CRLF 시퀀스만을 엄격하게 쓰지 않아 밀수 가능 | 2022-07 |
| CVE-2022-32215 | 같음 | 여러 줄로 된 Transfer-Encoding 헤더를 올바르게 처리하지 못해 밀수 가능 | 2022-07 |
| CVE-2021-21295 | Netty netty-codec-http2 < 4.1.60.Final | HTTP/2 요청에 원본 content-length가 있으면 검증 없이 전달해 HTTP/1.1 변환 시 밀수 가능 | 2021-03 |
| CVE-2021-21409 | Netty netty-codec-http2 < 4.1.61.Final | 단일 HEADERS 프레임(END_STREAM)에 붙은 content-length 검증 누락(직전 수정의 후속) | 2021-03 |
| CVE-2019-16869 | Netty < 4.1.42.Final | `Transfer-Encoding : chunked`처럼 콜론 앞 공백이 있는 헤더 처리 오류 | 2019-09 |
| CVE-2021-40346 | HAProxy 2.0~2.5 | htx_add_header의 정수 오버플로를 이용해 ACL을 우회하는 밀수 | 2021-09 |
| CVE-2019-20372 | Nginx < 1.17.7 (특정 error_page 설정) | error_page 설정과 결합해 밀수 가능 | 2020-01 |

표는 각 결함의 존재를 보여 줄 뿐, 현재 최신 버전이 모두 안전하다는 뜻은 아닙니다. 새로운 프록시·게이트웨이 제품과 HTTP/2 변환 구현에서 같은 종류의 결함이 계속 보고되고 있습니다.

---

## 6. 방어 원칙 — 필터링이 아니라 모호함 제거

OWASP HTTP Request Smuggling Prevention Cheat Sheet는 방어의 본질을 "페이로드 필터링이 아니라, 요청 경계에 대한 모호함을 없애는 것"으로 요약합니다. 대부분의 통제는 애플리케이션 코드가 아니라 프록시·로드 밸런서·HTTP 서버에 있고, 애플리케이션 개발자는 서버가 본문을 끝까지 읽도록 하고 오류 시 연결을 닫으며 애플리케이션 자체에서 인가를 다시 확인하는 역할을 맡습니다.

### 6.1 가능하면 HTTP/2를 종단 간으로 쓴다

클라이언트 쪽뿐 아니라 백엔드 쪽에서도 HTTP/2를 지원한다면, 앞단과 백엔드 사이도 HTTP/2로 두고 HTTP/1.1 다운그레이드를 끕니다. HTTP/2는 프레임으로 요청 길이를 정하므로 고전적인 CL/TE 밀수가 성립하지 않습니다. 다만 HTTP/2 요청에 들어 있는 content-length 값은 아래 규칙대로 검증해야 하고, 남아 있는 HTTP/1.1 구간에는 HTTP/1.1 프레이밍 규칙을 그대로 적용해야 합니다.

### 6.2 모호한 HTTP/1.1 프레이밍을 거부한다

OWASP 치트 시트가 정리한, RFC 9112의 규칙을 모든 구성요소에 일관되게 적용하고 선택지가 있으면 엄격한 쪽을 고르라는 권장 사항은 다음과 같습니다.

- Content-Length와 Transfer-Encoding이 모두 있는 요청은 거부합니다. 굳이 처리한다면 Transfer-Encoding만 사용하고, 중간자가 전달하려면 받은 Content-Length를 먼저 제거한 뒤 Transfer-Encoding으로 처리해야 하며, 어느 경우든 응답 후 연결을 닫습니다.
- Transfer-Encoding이 있는데 chunked가 마지막 coding이 아니면 400으로 거부하고 연결을 닫습니다.
- Content-Length가 무효이거나 서로 다른 값이 여러 개면 복구 불가능한 오류로 다룹니다.
- 헤더 이름과 콜론 사이의 공백, obs-fold, 요청 줄이나 헤더의 bare CR·bare LF가 있으면 400으로 거부하고 연결을 닫습니다. 난독화된 Transfer-Encoding을 인식하지 못하는 구성요소가 생기는 경로가 바로 여기입니다.
- 앞단은 모호한 요청을 정규화하거나 거부하고, 백엔드도 남아 있는 모호한 요청을 거부한 뒤 연결을 닫습니다.

### 6.3 HTTP/2에서 다운그레이드되는 요청을 검증한다

HTTP/2를 HTTP/1.1로 옮겨야 한다면, 옮긴 결과를 HTTP/1.1 요청으로서 검증한 뒤 전달합니다(RFC 9113 §8.2.1).

- 헤더 값에 CR, LF, NUL이 있거나 값의 앞뒤에 공백이 있거나, 헤더 이름에 콜론(의사 헤더의 맨 앞 콜론 제외), 대문자, 0x00~0x20, 0x7F~0xFF 문자가 있으면 malformed로 다룹니다.
- `transfer-encoding`을 비롯한 연결별 헤더가 있으면 malformed로 다룹니다. `TE` 헤더는 값이 `trailers` 하나일 때만 예외입니다(RFC 9113 §8.2.2).
- `content-length`가 DATA 프레임 길이의 합과 다르면 malformed로 다룹니다(RFC 9113 §8.1.1).

### 6.4 연결을 방어적으로 다룬다

- 본문을 무시하는 엔드포인트라도, 선언된 길이에 따라 본문을 읽거나 버립니다. "본문이 없는 요청"이라고 가정하지 않습니다. CL.0이 성립하는 지점이 정확히 이 가정입니다.
- 프레이밍 오류나 서버 수준 예외가 난 뒤에는 연결을 재사용하지 말고 닫습니다.
- 백엔드 연결 재사용을 끄면 일부 공격의 영향 범위는 줄지만 요청 터널링은 막지 못하고 성능 비용도 큽니다. 이것 하나에 의존하지 말고 다른 통제와 함께 검토합니다.
- 프록시, 로드 밸런서, HTTP 서버를 최신 버전으로 유지하고, 각 제품 문서에서 모호한 요청을 어떻게 처리하는지와 엄격하게 설정하는 방법을 확인합니다.

### 6.5 계층별로 무엇을 확인할지

| 계층 | 주된 방어 | 확인 포인트 |
|---|---|---|
| CDN·L7 로드 밸런서 | 클라이언트 구간 HTTP/2 종단, 다운그레이드 시 검증, 모호한 요청 거부 | HTTP/2 요청의 content-length·transfer-encoding·CRLF 값 처리, 백엔드 연결 재사용 정책 |
| 리버스 프록시(Nginx 등) | CL+TE 동시 존재 시 오류, 난독화·공백·제어문자 거부, 요청 버퍼링과 타임아웃 | 버전별 기본 정책(CHANGES 확인), 업스트림으로 전달되는 헤더 목록 |
| WAS(Tomcat 등) | 비정상 헤더 이름·값 400 거부, 호스트 헤더 불일치 거부, 헤더 수·크기 제한 | rejectIllegalHeader, allowHostHeaderMismatch, maxHeaderCount 등 커넥터 설정 |
| 애플리케이션(Spring) | 인가를 프록시에만 맡기지 않고 애플리케이션에서 재확인, 이상 요청 로깅·차단 | 필터에서의 방어는 심층 방어이며 프록시·WAS 파싱 자체를 바꾸지 못한다는 한계 인지 |
| 네트워크 | 백엔드가 앞단을 우회해 직접 노출되지 않도록 차단 | 보안 그룹·네트워크 정책으로 백엔드 인바운드 경로를 앞단으로 한정 |

---

## 7. 설정 예제 — Nginx와 Spring Boot(Tomcat)

### 7.1 Nginx가 이미 해 주는 것과 우리가 정해야 하는 것

Nginx 공식 CHANGES를 보면 Nginx는 오랜 기간에 걸쳐 모호한 요청을 거부하는 방향으로 바뀌었습니다. 주요 지점은 다음과 같습니다.

- 1.21.1(2021-07-06): 요청에 Content-Length와 Transfer-Encoding이 모두 있으면 항상 오류를 반환. 요청 줄과 헤더 이름에 공백이나 제어 문자를 쓰면 오류를 반환.
- 1.21.2(2021-08-31): Transfer-Encoding 헤더가 있는 HTTP/1.0 요청을 거부.
- 1.29.7(2026-03-24): proxy 모듈의 기본 프로토콜 버전이 1.1이 됨(이전 기본값은 1.0).
- 1.31.0(2026-05-13): HTTP/2·HTTP/3 요청에서 Connection, Proxy-Connection, Keep-Alive, Transfer-Encoding, Upgrade 헤더를 거부하고, TE 헤더는 trailers 외의 값을 거부.

다만 앞단 Nginx가 모호한 요청을 거부해도, 뒤의 업스트림이 클라이언트가 보낸 헤더 일부를 그대로 받아 해석할 여지는 남습니다. OWASP 치트 시트의 원칙에 따라 업스트림으로 넘기는 헤더를 정리하고, 요청 본문을 버퍼링하며, 타임아웃을 두는 설정 예는 다음과 같습니다.

```bash
# 예시 설정. 앞단 Nginx -> 업스트림(백엔드) 구간.
server {
    listen 443 ssl;
    http2 on;                      # 1.25.1 이상. 그 이전에는 listen 443 ssl http2;

    client_header_timeout 10s;     # 헤더가 늦게 끝나는 요청을 오래 붙잡지 않는다
    client_body_timeout   10s;
    client_max_body_size  10m;

    location /api/ {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;

        # 빈 값으로 지정한 헤더 필드는 프록시 요청에서 빠진다(nginx 문서).
        # 클라이언트가 보낸 Transfer-Encoding 표기가 업스트림에 그대로 닿지 않게 한다.
        proxy_set_header Transfer-Encoding "";

        # 요청 본문을 끝까지 읽어 버퍼링한 뒤 업스트림으로 보낸다(기본값 on).
        proxy_request_buffering on;
    }
}
```

여기서 `proxy_set_header Transfer-Encoding "";`는 nginx 문서에 적힌 대로 "값이 빈 문자열이면 그 헤더 필드를 프록시 서버로 전달하지 않는다"는 동작을 이용한 것입니다. 본문을 버퍼링하는 경로에서는 이 조합이 전달 헤더를 단순하게 만드는 데 도움이 되지만, 대용량 스트리밍 업로드처럼 버퍼링을 끄는 경로는 별도로 검토해야 합니다. 또 업스트림에 `keepalive`를 두어 연결을 재사용하는지 여부도 함께 봐야 합니다. 연결을 재사용하면 성능은 좋아지지만, 밀수가 성립했을 때 영향이 다른 사용자에게 번질 수 있습니다.

### 7.2 Tomcat과 Spring Boot에서의 설정

Apache Tomcat 10.1 HTTP Connector 문서(2026-12-31 확인)는 다음 기본값을 안내합니다.

- rejectIllegalHeader: 헤더 이름이 토큰이 아니거나 값이 잘못된 요청을 400으로 거부할지 정합니다. 기본값은 true(거부)이며, Tomcat 11부터는 속성이 제거되고 항상 true로 고정됩니다.
- allowHostHeaderMismatch: 요청 줄의 호스트와 Host 헤더가 다르면 거부하는지 정합니다. 기본값 false(거부)이며, Tomcat 11부터는 항상 false로 고정됩니다.
- maxHeaderCount: 요청 하나가 가질 수 있는 헤더 수. 기본값 100.
- maxSwallowSize: 클라이언트가 보냈지만 서버가 무시하기로 한 본문을 대신 읽어 주는 최대 크기. 기본값 2097152(2 MiB).

Spring Boot에서는 커넥터 커스터마이저로 이 값들을 명시하고, 필터를 하나 두어 애플리케이션 수준의 방어 심층화와 로깅을 할 수 있습니다.

```java
@Configuration
public class TomcatHardeningConfig {

    @Bean
    WebServerFactoryCustomizer<TomcatServletWebServerFactory> tomcatConnectorHardening() {
        return factory -> factory.addConnectorCustomizers(connector -> {
            // Tomcat 9/10 기본값이지만 다른 설정이 덮었을 수 있으므로 명시한다.
            // Tomcat 11부터는 이 두 속성이 제거되고 안전한 값으로 고정된다.
            connector.setProperty("rejectIllegalHeader", "true");
            connector.setProperty("allowHostHeaderMismatch", "false");
            connector.setProperty("maxHeaderCount", "100");
        });
    }
}
```

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class AmbiguousFramingGuard extends OncePerRequestFilter {

    private static final Logger log = LoggerFactory.getLogger(AmbiguousFramingGuard.class);

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String te = request.getHeader("Transfer-Encoding");
        String cl = request.getHeader("Content-Length");

        if (te != null && cl != null) {                    // RFC 9112 §6.3: 모호한 요청
            reject(request, response, "CL+TE");
            return;
        }
        if (te != null && !"chunked".equalsIgnoreCase(te.trim())) {
            reject(request, response, "TE=" + te);
            return;
        }
        if (cl != null && !isSingleDecimal(request.getHeaders("Content-Length"))) {
            reject(request, response, "CL=" + cl);
            return;
        }
        filterChain.doFilter(request, response);
    }

    private boolean isSingleDecimal(Enumeration<String> values) {
        String first = null;
        while (values.hasMoreElements()) {
            String v = values.nextElement().trim();
            if (!v.matches("[0-9]{1,18}")) return false;   // 음수, 소수, 부호 등은 무효
            if (first == null) first = v;
            else if (!first.equals(v)) return false;       // 서로 다른 값은 무효
        }
        return first != null;
    }

    private void reject(HttpServletRequest request, HttpServletResponse response, String reason)
            throws IOException {
        log.warn("ambiguous request framing: path={} reason={}", request.getRequestURI(), reason);
        response.setHeader("Connection", "close");
        response.sendError(HttpServletResponse.SC_BAD_REQUEST, "Ambiguous request framing");
    }
}
```

두 가지 한계를 분명히 해 둡니다. 첫째, 이 필터는 서블릿 컨테이너가 헤더를 파싱한 뒤에 실행되므로, 컨테이너가 이미 받아들인 요청의 파싱 결과 자체를 되돌리지 못합니다. 방어의 본체는 앞단 프록시와 WAS의 파서 설정이고, 필터는 이상 요청을 조기에 거부하고 로그·알림을 남기는 보조 장치입니다. 둘째, RFC 9112 §6.3은 같은 값이 쉼표로 반복된 Content-Length는 단일 값으로 처리해도 된다고 허용하지만, 위 예제는 보수적으로 모두 거부합니다. 정상 클라이언트가 이런 헤더를 보내는 경우는 드물기 때문에 거부가 안전한 선택입니다. 마지막으로, 인가 로직은 프록시나 WAF에만 두지 말고 Spring Security 등 애플리케이션 계층에서도 반드시 다시 확인해야 합니다.

---

## 8. 탐지와 검증 — 무엇을 다시 테스트할 것인가

### 8.1 테스트 환경과 도구

OWASP 치트 시트는 프로덕션과 같은 CDN, 로드 밸런서, 프록시 체인을 그대로 통과시켜 테스트하라고 권합니다. 밀수는 개별 서버의 버그가 아니라 구성요소 사이의 해석 차이에서 나오므로, 한 구간만 떼어 놓고 테스트하면 결과가 실제와 달라집니다. 또한 일부 프로브는 취약한 시스템에서 다른 사용자의 요청을 방해할 수 있으므로 가능하면 비프로덕션 환경에서 테스트합니다.

도구로는 PortSwigger가 공개한 Burp Suite 확장 HTTP Request Smuggler가 널리 쓰입니다. Burp Repeater에서는 요청을 HTTP/2로 보낼지 HTTP/1.1로 보낼지 Inspector의 Request attributes에서 바꿀 수 있고, "Update Content-Length" 옵션을 꺼야 직접 계산한 길이를 그대로 보낼 수 있습니다. 여러 요청을 같은 연결로 연달아 보내는 "Send group in sequence (single connection)" 기능도 확인에 쓰입니다.

### 8.2 타이밍 프로브

PortSwigger Web Security Academy가 소개하는 가장 일반적인 탐지법은 응답 지연을 관찰하는 것입니다. 예를 들어 CL.TE가 의심되면 다음과 같은 요청을 보냅니다.

```text
POST / HTTP/1.1
Host: target.example
Transfer-Encoding: chunked
Content-Length: 4

1
A
X
```

앞단은 Content-Length 4를 믿어 `1\r\nA`까지만 백엔드로 넘깁니다. 백엔드는 chunked로 읽어 1바이트 청크 `A`를 처리한 뒤 다음 청크 크기 줄이 끝나기를 기다리며 멈춥니다. 그래서 응답이 눈에 띄게 지연됩니다. TE.CL이 의심되면 Content-Length 6과 chunked 본문 `0\r\n\r\nX` 형태로 비슷한 지연을 관찰합니다. 문서는 CL.TE 테스트를 먼저 하고, 그 결과에 따라 TE.CL 테스트를 이어 하라고 권합니다. TE.CL 프로브가 CL.TE 취약점이 있는 시스템에서 다른 사용자 요청을 방해할 수 있기 때문입니다.

### 8.3 차분 응답으로 확인하기

타이밍으로 가능성이 보이면, 공격 요청과 정상 요청을 서로 다른 연결로 빠르게 연달아 보내 정상 요청의 응답이 오염되는지(예: 404가 대신 오는지) 확인하는 차분 응답 테스트로 확정합니다. 이때 공격 요청과 정상 요청은 같은 URL과 파라미터를 쓰는 것이 좋고, 응답 간섭이 다른 사용자에게 나타날 수 있다는 점을 항상 염두에 둬야 합니다. 실제 운영 서비스에서는 충분한 주의 없이 반복하지 않도록 합니다.

### 8.4 검증 테스트 매트릭스

| 테스트 | 요청 형태 | 안전한 기대 결과 |
|---|---|---|
| CL+TE 동시 | Content-Length와 Transfer-Encoding: chunked를 함께 | 400 + 연결 종료 |
| CL 중복·불일치 | Content-Length: 5와 Content-Length: 6, 또는 5, 6 나열 | 400 + 연결 종료 |
| CL 형식 오류 | Content-Length: +7, 7.0, -7 등 | 400 + 연결 종료 |
| TE 난독화 | Transfer-Encoding : chunked, xchunked, 중복 TE, 탭·공백 변형 | 400 + 연결 종료 |
| 줄바꿈 이상 | 헤더 사이 bare LF, obs-fold | 400 + 연결 종료 |
| HTTP/1.0 + TE | HTTP/1.0 요청에 Transfer-Encoding | 거부 또는 처리 후 연결 종료 |
| HTTP/2 + TE | HTTP/2 요청에 transfer-encoding: chunked | malformed 처리(PROTOCOL_ERROR 또는 400) |
| HTTP/2 CL 불일치 | content-length 값과 DATA 프레임 길이 합이 다름 | malformed 처리 |
| HTTP/2 헤더 값 CRLF | 헤더 값 안에 CR, LF, NUL | malformed 처리 |
| 헤더 이름 대문자·콜론 | HTTP/2 요청의 헤더 이름에 대문자 또는 콜론 | malformed 처리 |
| CL.0 엔드포인트 | 정적 파일, 리다이렉트, 헬스 체크에 POST와 본문 전송 | 본문을 읽거나 버린 뒤 다음 요청이 섞이지 않음 |
| H2C 전환 | Upgrade: h2c 요청 후 전환된 연결 재사용 | 전환 경로에서 파싱 상태 불일치 없음 |

---

## 9. 실무 검증 체크리스트

- 요청 경로 지도 작성: 클라이언트 → CDN → 로드 밸런서 → 리버스 프록시 → WAS 구간마다 제품, 버전, 사용 중인 HTTP 버전(HTTP/1.1, HTTP/2, h2c)을 표로 적는다.
- 모든 구간에서 Content-Length와 Transfer-Encoding이 함께 있는 요청을 거부하고 연결을 닫는지 확인한다. 허용한다면 전달 전 Content-Length 제거와 연결 종료가 함께 지켜지는지 본다.
- Transfer-Encoding 난독화(xchunked, 콜론 앞 공백, 중복 헤더, 탭·공백, bare LF)와 obs-fold를 거부하는지 확인한다.
- Content-Length의 형식 오류와 서로 다른 값의 중복을 거부하는지 확인한다.
- HTTP/2를 종단 간으로 쓰는지, 다운그레이드가 남아 있다면 RFC 9113 §8.2.1·§8.2.2·§8.1.1의 검증을 수행하는지 확인한다.
- 백엔드가 본문을 무시하는 엔드포인트(정적 파일, 리다이렉트, 헬스 체크, 오류 페이지)를 목록화하고, 그 경로에 본문을 붙여 다음 요청이 섞이지 않는지 테스트한다.
- 프레이밍 오류나 예외가 난 뒤 백엔드 연결이 닫히고 연결 풀에서 제거되는지 확인한다.
- 백엔드 연결 재사용(keepalive) 정책과 그로 인한 영향 범위를 검토한다. 재사용을 끄는 것만으로 안심하지 않는다.
- 인가를 앞단 프록시나 WAF에만 두지 않고 애플리케이션(Spring Security 등)에서 다시 확인하는지 점검한다.
- Nginx, Tomcat, CDN, 로드 밸런서를 최신 버전으로 유지하고, 표 5.5의 CVE 같은 공개 결함과 자신의 버전을 주기적으로 대조한다.
- 모니터링: 400 응답 급증, 업스트림 프로토콜 오류, Content-Length 불일치 로그, 예상치 못한 응답 지연·타임아웃, 같은 연결에서 비정상 응답 순서를 경보 대상으로 둔다.
- 테스트: Burp HTTP Request Smuggler와 프로덕션과 동일한 체인의 스테이징 환경에서 위 테스트 매트릭스를 자동화하되, 다른 사용자 트래픽을 방해하지 않는 범위에서 수행한다.

---

## 10. 마무리 — 경계는 두 곳에서 같은 방식으로 계산되어야 한다

HTTP 요청 밀수는 WAF가 막을 페이로드의 문제가 아닙니다. 요청 하나가 어디서 끝나는지를 Content-Length로 계산하는 구성요소와 Transfer-Encoding으로 계산하는 구성요소가 같은 연결 위에서 서로 다른 답을 내는 순간 성립합니다. 그래서 방어의 출발점은 "수상한 문자열 차단"이 아니라, RFC 9112와 RFC 9113의 프레이밍 규칙을 모든 구간에 똑같이 적용하고, 재량이 있는 부분에서는 엄격한 쪽을 고르며, 오류가 나면 연결을 닫는 것입니다.

실무적으로는 세 가지가 가장 큰 효과를 냅니다. 가능하면 HTTP/2를 종단 간으로 사용하고, 다운그레이드되는 요청의 헤더를 RFC 9113 기준으로 검증하고, 각 구성요소가 모호한 HTTP/1.1 요청을 거부하도록 버전과 설정을 맞추는 것입니다. 그리고 그 위에 프록시와 WAF만 믿지 않고 애플리케이션에서 인가를 다시 확인하는 습관이 더해져야 밀수가 성립해도 피해가 권한 밖으로 번지지 않습니다.

### 참고 문서

- RFC 9112, HTTP/1.1 (IETF, 2022-06), 특히 §2.2, §5.1, §5.2, §6.1~6.3, §9.3, §11.2: `https://www.rfc-editor.org/rfc/rfc9112.html`
- RFC 9113, HTTP/2 (IETF, 2022-06), 특히 §8.1.1, §8.2.1, §8.2.2: `https://www.rfc-editor.org/rfc/rfc9113.html`
- OWASP HTTP Request Smuggling Prevention Cheat Sheet: `https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Request_Smuggling_Prevention_Cheat_Sheet.html`
- OWASP WSTG, Testing for HTTP Request Smuggling: `https://wstg.owasp.org/latest/11-Injection/20-HTTP_Request_Smuggling/`
- PortSwigger Web Security Academy, HTTP request smuggling: `https://portswigger.net/web-security/request-smuggling`
- PortSwigger Web Security Academy, Finding HTTP request smuggling vulnerabilities: `https://portswigger.net/web-security/request-smuggling/finding`
- PortSwigger Web Security Academy, Advanced HTTP request smuggling: `https://portswigger.net/web-security/request-smuggling/advanced`
- PortSwigger Research, HTTP Desync Attacks: Request Smuggling Reborn (2019): `https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn`
- PortSwigger Research, Browser-Powered Desync Attacks (2022): `https://portswigger.net/research/browser-powered-desync-attacks`
- Nginx CHANGES: `https://nginx.org/en/CHANGES`
- Apache Tomcat 10.1 Configuration Reference, The HTTP Connector: `https://tomcat.apache.org/tomcat-10.1-doc/config/http.html`
- NVD CVE 기록: CVE-2023-25690, CVE-2022-32213, CVE-2022-32214, CVE-2022-32215, CVE-2021-21295, CVE-2021-21409, CVE-2019-16869, CVE-2021-40346, CVE-2019-20372

