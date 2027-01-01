# [ERP 연동] SAP IDoc 오류 상태(51, 53 등)와 재처리: WE02, WE19, BD87로 막힌 IDoc 점검

SAP GUI의 모니터링 화면(WE02, WE05, BD87)이나 운영 알림에서 SAP IDoc 상태 코드 두 자리(51, 53, 64 등)를 마주하면, 51과 53을 나란히 오류 코드로 읽기 쉽습니다. 하지만 **53은 인바운드 IDoc이 애플리케이션 문서를 정상적으로 게시했다는 성공 상태**이고, **51은 같은 단계에서 문서를 게시하지 못했다는 실패 상태**입니다. 게다가 51이라는 숫자 자체는 원인을 알려 주지 않습니다. 원인은 그 IDoc에 붙은 상태 레코드의 메시지(예: 마스터 데이터 누락, 마감된 회계기간, 잠긴 객체)에 들어 있습니다.

재처리도 마찬가지입니다. BD87, WE19, RBDMANI2를 모두 "51을 다시 돌리는 도구"로 뭉뚱그리면 이미 만들어진 문서를 중복 게시하거나, 다시 살릴 수 있는 IDoc을 68로 닫아 버리거나, 운영 시스템에서 WE19로 새 문서를 만들어 버리는 사고로 이어집니다.

본 아티클에서는 SAP Help Portal의 IDoc 상태 코드 목록과 SAP Library의 IDoc Interface/ALE 문서를 기준으로 인바운드와 아웃바운드 상태 코드를 정확히 구분하고, WE02·WE05로 상태 레코드를 읽는 방법, WE19로 복사본을 수정해 검증하는 방법, BD87과 표준 재처리 프로그램(RBDMANI2, RBDAPP01, RSEOUT00, BD83, BD84 등)을 상황별로 고르는 기준, 상태 68로 닫는 판단과 주의사항을 분석합니다.

이 글은 2027-01-01에 확인한 SAP Help Portal의 IDoc Statuses List(help.sap.com/docs/SUPPORT_CONTENT/abap/3353525129.html), SAP Library의 IDoc Interface/ALE 문서(Error handling, Test Tool, Processing Technical IDoc Errors, Checking Queue Status), SAP KBA 공개 요약과 SAP Community 자료를 근거로 작성했습니다. 필자가 실제 SAP 시스템에서 51·53 오류를 재현하거나 부하 시험을 수행한 결과는 없으며, 본문의 예시 메시지와 화면 조각은 표준 상태 텍스트를 바탕으로 설명용으로 재구성한 것입니다. 상태 코드의 영문 텍스트는 릴리스와 시스템 언어에 따라 번역이 다를 수 있고, 트랜잭션·프로그램·KBA 번호도 사용 중인 릴리스에서 한 번 더 확인해야 합니다. KBA 문서는 로그인이 필요한 전문 대신 공개된 제목과 요약만 확인했습니다.

이 블로그의 ERP 카테고리에는 이미 [SAP OData와 REST API 연동 패턴](https://find-marshmello.tistory.com/309), [SAP ERP 연동을 위한 비동기 전표 처리 시스템](https://find-marshmello.tistory.com/110), [SAP NetWeaver Gateway란?](https://find-marshmello.tistory.com/96), [SAP CPI와 SAP RAP에 대한 명확한 개념 정리](https://find-marshmello.tistory.com/95)가 있습니다. 309번 글은 IDoc을 여러 연동 방식 중 하나로만 언급하므로, 이 글은 IDoc 자체의 상태 코드와 재처리에 초점을 맞춥니다. 기존 글은 수정하지 않았습니다.

---

## 1. 상태 코드를 읽기 전에: 방향과 대역부터 구분합니다

### 1.1 아웃바운드는 01~49, 인바운드는 50~99

SAP의 상태 데이터 요소 `EDI_STCTRL` 설명에 따르면 아웃바운드 IDoc 상태는 `01`~`49`, 인바운드 IDoc 상태는 `50`~`99`입니다. **같은 두 자리 숫자라도 방향이 다르면 의미가 전혀 다릅니다.** 예를 들어 `30`은 아웃바운드 IDoc이 디스패치를 기다리는 상태이고, `68`은 인바운드 IDoc을 더 이상 처리하지 않겠다는 종료 상태입니다. `02`는 아웃바운드에서 포트로 데이터를 넘기다 실패했다는 뜻이고, 인바운드에는 같은 의미의 `02`가 없습니다.

방향은 컨트롤 레코드 테이블 `EDIDC`의 `DIRECT` 필드에 저장됩니다. `1`이 아웃바운드, `2`가 인바운드입니다. WE02나 WE05에서 상태 코드만 보고 판단하지 말고, 선택 화면의 방향(Direction)과 IDoc 번호로 방향을 먼저 확인해야 합니다.

| 구분 | DIRECT 값 | 상태 코드 대역 | 정상 종료 상태 | 대표 대기 상태 | 대표 오류 상태 |
|---|---|---|---|---|---|
| 아웃바운드 | 1 | 01~49 | 03(포트 전달), 이후 12(디스패치 확인) | 30 | 02, 26, 29 |
| 인바운드 | 2 | 50~99 | 53(애플리케이션 문서 게시 완료) | 64, 66, 75 | 51, 56, 60, 63, 65 |

### 1.2 상태는 컨트롤 레코드와 상태 레코드에 나뉘어 저장됩니다

IDoc 상태를 저장하는 테이블은 세 가지입니다.

- `EDIDC`: 컨트롤 레코드. IDoc 번호(`DOCNUM`), 방향(`DIRECT`), 현재 상태(`STATUS`), 메시지 타입(`MESTYP`), 기본 타입(`IDOCTP`), 송신·수신 파트너(`SNDPRN`, `RCVPRN`), 생성일시가 들어 있습니다.
- `EDIDS`: 상태 레코드 이력. 처리 단계마다 한 줄씩 쌓입니다. `COUNTR`(순번), `LOGDAT`·`LOGTIM`, `STATUS`, `STACOD`, `STATXT`(70자 상태 텍스트), `STAMID`·`STAMNO`(메시지 클래스·번호), `STAPA1`~`STAPA4`(메시지 변수), `STATYP`(메시지 유형 A, W, E, S, I), `UNAME`, `APPL_LOG`(애플리케이션 로그 ID), `TID`(tRFC 트랜잭션 ID) 등을 담습니다.
- `TEDS1`: 상태 코드 기준 정보. `STATUS`, `ROUTID`, `DIRECT`, `LAYER`(A: SAP 애플리케이션, I: IDoc 인터페이스, S: 외부 EDI 서브시스템), `EVCODS` 필드가 있습니다. SE16에서 조회할 수 있습니다.

| 테이블 | 담는 것 | 실무에서 보는 필드 |
|---|---|---|
| EDIDC | 컨트롤 레코드, 현재 상태 | DOCNUM, DIRECT, STATUS, MESTYP, IDOCTP, SNDPRN, RCVPRN, CREDAT, CRETIM |
| EDIDS | 상태 레코드 이력, 오류 메시지 | COUNTR, STATUS, STATXT, STAMID, STAMNO, STAPA1~4, STATYP, UNAME, APPL_LOG, TID |
| TEDS1 | 상태 코드 정의와 계층 | STATUS, DIRECT, LAYER, ROUTID |

### 1.3 최신 상태는 맨 위, 이력 전체를 봅니다

WE02의 상태 레코드 목록은 보통 가장 최근 상태가 맨 위에 표시됩니다. EDIDS에서는 `COUNTR`가 증가하는 순번이므로 최신 레코드는 값이 가장 큽니다. `EDIDC-STATUS`만 보면 "지금 51이다"는 사실만 알 수 있고, 그 전에 50과 64를 거쳤는지, 51 레코드가 여러 번 쌓였는지는 EDIDS 이력을 봐야 알 수 있습니다.

재처리를 반복한 IDoc은 51 상태 레코드가 여러 줄로 늘어납니다. 화면 맨 위의 51 한 줄만 읽고 "또 51이네"라고 판단하면, 이전 시도에서 이미 다른 오류 메시지가 나왔거나 같은 원인으로 계속 실패했다는 사실을 놓치기 쉽습니다. 상태 레코드 이력 전체와 각 레코드의 롱텍스트를 함께 확인하는 습관이 필요합니다.

---

## 2. 인바운드 상태 코드: 53은 성공, 51은 게시 실패입니다

### 2.1 상태 53은 오류가 아닙니다

> 53 Application document posted: 인바운드 IDoc이 애플리케이션 문서(판매오더, 인보이스, 자재문서 등)를 정상적으로 게시해 마친 최종 성공 상태입니다. 모니터링과 알림에서 53은 오류로 집계하지 않습니다.

SAP Help Portal의 IDoc Statuses List는 인바운드의 "IDoc Processed Successfully"에 `50 IDoc added`와 `53 Successful posting`을, "Errors in IDoc Processing"에 `51`, `56`, `60`, `61`, `63`, `65`, `69`를 따로 적어 두었습니다. 다시 말해 51과 53은 같은 애플리케이션 계층 결과의 실패와 성공 짝일 뿐, 둘 다 오류 목록에 들어가는 코드가 아닙니다.

53을 오류로 오해하는 흔한 이유는 세 가지입니다.

- 상태 코드 목록을 훑어보다 51과 53이 나란히 보여서 둘 다 오류로 기억하게 됩니다. 일부 오류 코드 표가 51, 52, 53처럼 성공 코드까지 함께 나열하는 경우도 있습니다.
- 53 뒤에 51이 다시 찍힌 사례를 보고 "53도 오류"라고 생각합니다. SAP Community에는 커스텀 인바운드 함수 모듈에서 상태 레코드 테이블을 비우지 않거나 잘못된 상태를 쓰면서 51이 53 뒤에 남은 사례가 논의되어 있습니다. 표준 처리라면 성공 시 최종 상태는 53이고, 실패 시 51입니다.
- 모니터링 알림 규칙에 "51, 53"을 그대로 복사해 넣은 경우입니다. 이런 규칙은 정상 게시된 IDoc을 매번 오류로 세어 알림 피로를 만듭니다.

또 하나 기억할 점이 있습니다. **53은 사람이 직접 만들면 안 됩니다.** 53은 "문서가 게시되었다"는 뜻이므로, 게시하지 않고 닫고 싶다면 53이 아니라 68을 씁니다. 53 IDoc의 문서가 정말 생성됐는지는 상태 레코드의 메시지나 애플리케이션 로그(SLG1)에서 문서 번호를 확인하고, 해당 비즈니스 객체를 조회해 한 번만 존재하는지 보면 됩니다.

### 2.2 인바운드 상태 코드 정리

아래 표는 SAP Help Portal의 IDoc Statuses List, 공개된 SAP 상태 코드 목록, SAP Community 자료를 바탕으로 인바운드 코드를 정리한 것입니다. 분류(성공, 대기, 오류, 정보, 종료)는 SAP의 상태 설명을 따랐습니다. 릴리스에 따라 일부 문구가 다를 수 있으므로 운영 시스템에서는 `TEDS1`을 한 번 확인하는 편이 안전합니다.

| 코드 | SAP 영문 텍스트 | 의미와 분류 | 먼저 확인할 것 |
|---|---|---|---|
| 50 | IDoc added | IDoc이 수신되어 추가됨(시작, 정보). 보통 바로 다음 상태로 넘어갑니다 | 이 상태에 오래 머물면 파트너 프로파일과 큐 확인 |
| 51 | Application document not posted | 애플리케이션 문서 미게시(오류) | 상태 레코드 롱텍스트, SLG1, 마스터 데이터, 마감기간, 잠금 |
| 52 | Application document not fully posted | 일부 항목만 게시(부분 오류, 경고). HRMD_A 같은 메시지에서 흔합니다 | 실패한 항목과 성공한 항목 구분 |
| 53 | Application document posted | 애플리케이션 문서 게시 완료(최종 성공) | 생성된 문서 번호와 문서 1건 존재 여부 확인 후 종료 |
| 54 | Error during formal application check | 형식 애플리케이션 검사 오류(오류) | 검사 규칙과 세그먼트 값 |
| 55 | Formal application check OK | 형식 애플리케이션 검사 통과(정보) | 다음 단계 진행 여부 |
| 56 | IDoc with errors added | 오류가 있는 IDoc으로 추가됨(오류) | WE20 인바운드 파트너 프로파일, 컨트롤 레코드의 파트너·메시지 타입 |
| 57 | Test IDoc: error during application check | 테스트 IDoc 애플리케이션 검사 오류(오류) | 테스트 데이터 여부 |
| 58 | IDoc copy from R/2 connection | R/2 연결 복사본(정보) | 레거시 R/2 연동 여부 |
| 60 | Error during syntax check of IDoc (inbound) | 인바운드 구문 검사 오류(오류) | IDoc 타입·세그먼트 구조와 필수 필드(WE30, WE31, WE60) |
| 61 | Processing despite syntax error (inbound) | 구문 오류에도 처리(경고) | 처리 결과와 생성 문서 확인, 구조는 발신 측에서 수정 |
| 62 | IDoc passed to application | 애플리케이션에 전달됨(정보, 중간 상태) | 정상 흐름이면 53으로 이어짐. 이 상태에 머물면 애플리케이션 로그 확인 |
| 63 | Error passing IDoc to application | 애플리케이션 전달 오류(오류) | WE20 프로세스 코드, WE42·WE57 인바운드 함수 모듈, 권한 |
| 64 | IDoc ready to be passed to application | 애플리케이션 전달 대기(대기) | WE20 인바운드 처리 모드, RBDAPP01·BD20 작업과 변형(SM37) |
| 65 | Error in ALE service | ALE 서비스 오류(오류) | 파트너 프로파일(WE20), ALE 설정과 변환 규칙 |
| 66 | IDoc is waiting for predecessor IDoc (serialization) | 선행 IDoc 대기(대기) | 직렬화 그룹의 선행 IDoc이 먼저 처리되어야 함 |
| 68 | Error, no further processing | 오류, 추가 처리 없음(종료) | 누가 왜 닫았는지, 대체 문서가 있는지 확인. 재처리 대상에서 제외됨 |
| 69 | IDoc was edited | 편집된 IDoc(정보) | 원본 70, 편집본 재처리(BD87, RBDAGAIE), 편집 사유 |
| 70 | Original of an IDoc which was edited | 편집 전 원본(정보) | 감사 추적용이며 처리할 수 없음 |
| 71 | IDoc reloaded from archive | 아카이브에서 다시 로드됨(정보) | 아카이브 조회 목적 |
| 73 | IDoc archived | 아카이브됨(정보) | 조치 없음 |
| 74 | IDoc was created by test transaction | 테스트 트랜잭션으로 생성됨(정보) | 운영 데이터 혼입 여부 |
| 75 | IDoc is in inbound queue | 인바운드 큐 대기(qRFC, 대기) | SMQ2, WEINBQUEUE, 큐를 막는 선행 LUW |

### 2.3 어느 계층에서 막혔는지로 원인을 좁힙니다

인바운드 오류는 숫자보다 "어느 계층에서 막혔는가"로 나누면 훨씬 빨리 좁혀집니다. `TEDS1-LAYER`는 상태가 SAP 애플리케이션(A), IDoc 인터페이스(I), 외부 EDI 서브시스템(S) 중 어느 계층에서 발생했는지 구분해 줍니다.

| 계층 | 관련 코드 | 의미 | 어디를 보나 |
|---|---|---|---|
| 파트너 프로파일·ALE | 56, 65 | IDoc은 들어왔는데 누가 어떤 메시지 타입을 어떻게 처리할지 정하지 못함 | WE20의 인바운드 파라미터, 컨트롤 레코드의 파트너 번호·파트너 타입·메시지 타입, BD64 |
| 구문 | 60, 61 | 세그먼트 구조가 IDoc 타입 정의와 맞지 않음 | WE30·WE31·WE60, WE19에서 구조 비교 |
| 애플리케이션 전달 | 62, 63, 64 | 프로세스 코드와 인바운드 함수 모듈 호출 단계 | WE20 프로세스 코드, WE42·WE57, SM37의 RBDAPP01 작업 |
| 애플리케이션 게시 | 51, 52, 53 | 인바운드 함수 모듈이 비즈니스 문서를 게시 | WE02 롱텍스트, SLG1, 마스터 데이터와 설정 |
| 종료·편집 | 31, 32, 33, 68, 69, 70 | 닫기 결정 또는 편집본 | 처리 결정 기록, 원본과 편집본 비교 |

예를 들어 51과 56은 둘 다 "인바운드에서 실패"처럼 보이지만 원인은 다릅니다. 56은 IDoc을 받긴 했는데 처리 방법(파트너 프로파일)을 찾지 못한 것이고, 51은 파트너 프로파일과 함수 모듈까지는 갔는데 애플리케이션이 문서를 만들지 못한 것입니다. SAP Help의 IDoc Statuses List는 56에 대해 "You should never see this error code"라고 적어 두었지만, 실제로는 파트너 프로파일이 없거나 비활성인 경우, 컨트롤 레코드의 파트너 타입이 WE20과 다른 경우에 56이 남습니다. 관련 자료에서 인용된 SAP KBA 3547363과 1916563에는 각각 메시지 E0332(파트너 프로파일 누락)와 E0333(파트너 프로파일 비활성)과 함께 56이 관찰된 사례가 언급됩니다.

### 2.4 51의 원인은 코드가 아니라 상태 레코드 메시지에 있습니다

51은 "애플리케이션 문서가 게시되지 않았다"는 결과만 말합니다. 원인은 마스터 데이터 누락(고객, 공급업체, 비즈니스 파트너, 자재, 플랜트 확장), 마감된 회계기간, 다른 사용자가 잠근 객체, 이미 존재하는 문서, 가격·세금·계정 결정 설정, 커스텀 검증 규칙 등 다양합니다. 그래서 **51을 처리하는 첫 단계는 코드를 다시 보는 것이 아니라 상태 레코드의 메시지를 읽는 것**입니다.

```text
아래는 설명을 위해 표준 상태 텍스트를 바탕으로 재구성한 예시입니다.

IDoc 0000000123456789 | 방향 2(인바운드) | 메시지 타입 ORDERS | 기본 타입 ORDERS05
상태 레코드 (최신이 위)
51 | 2027-01-01 09:12:44 | E | STAMID=ZSD_ORDER | STAMNO=012 | STAPA1=1000 | STATXT=Posting period 2026/12 is not open
64 | 2027-01-01 09:12:40 | I | IDoc ready to be passed to application
50 | 2027-01-01 09:12:39 | I | IDoc added
```

위 예시에서 봐야 할 것은 `51`이라는 숫자가 아니라 `STAMID`·`STAMNO`·`STAPA1`과 `STATXT`입니다. 메시지 클래스와 번호로 SE91의 메시지 원문을 확인하고, 파라미터가 있으면 어떤 객체(예: 회계기간 2026/12, 플랜트 1000)가 문제인지 해석합니다. `STATXT`는 70자로 잘려 있을 수 있으므로 WE02에서 상태 레코드를 더블클릭해 롱텍스트를 보고, 애플리케이션 로그가 연결되어 있으면 SLG1에서 같은 시각·사용자·객체로 조회합니다. ABAP 덤프가 의심되면 ST22도 함께 봅니다.

### 2.5 대기 상태 64, 66, 75는 오류가 아닙니다

- `64`: WE20 인바운드 파라미터가 "백그라운드 프로그램으로 처리"나 "IDoc 수집(Collect)"으로 되어 있으면 IDoc은 64에 머물렀다가 RBDAPP01(트랜잭션 BD20)이나 BD87이 처리합니다. 즉시 처리 설정이어도 부하가 크면 64에 남을 수 있습니다. SM37에서 RBDAPP01 작업과 변형이 이 메시지 타입·파트너를 포함하는지 확인합니다.
- `66`: 직렬화(serialization) 그룹에서 선행 IDoc을 기다리는 상태입니다. 같은 그룹의 앞 IDoc이 51 등으로 막혀 있으면 뒤 IDoc도 66에 머뭅니다. 뒤 IDoc만 재처리하지 말고 선행 IDoc부터 해결합니다.
- `75`: qRFC로 수신된 IDoc이 인바운드 큐에 있는 상태입니다. IDoc 자체 오류가 아니라 큐 문제이므로 SMQ2와 WEINBQUEUE에서 큐를 막는 LUW를 확인합니다. 필요하면 RSEINBQUEUE, RSEINBQUEUE_PARTNER로 큐 처리를 시작할 수 있습니다.

---

## 3. 아웃바운드 상태 코드: 03, 12, 30과 02, 26, 29

### 3.1 정상 경로는 01 → 30 → 03 → 12입니다

아웃바운드 IDoc은 애플리케이션에서 생성되면 `01`(IDoc created)이 됩니다. 파트너 프로파일(WE20)의 아웃바운드 처리 모드가 수집(Collect, 모드 4)이면 `30`(IDoc ready for dispatch)이 되어 RSEOUT00(트랜잭션 WE14 또는 BD87)이 디스패치할 때까지 기다립니다. 즉시 전송(모드 2)이면 생성 직후 포트로 넘어가 `03`(Data passed to port OK)이 됩니다. 이후 EDI 서브시스템이나 RFC 계층이 전송을 확인하면 `12`(Dispatch OK)로 갱신됩니다. `03`을 `12`로 바꾸는 상태 갱신은 BD75(RBDMOIND)가 담당하며, tRFC 통신이 정상 종료된 IDoc만 12가 됩니다.

여기서 중요한 구분이 있습니다. **`03`은 SAP가 IDoc 데이터를 포트에 넘겼다는 발신 측의 성공이고, 수신 시스템이 문서를 게시했다는 확인이 아닙니다.** 수신 시스템은 자기 IDoc 번호를 따로 발급받아 `50` → `64` → `53`(또는 51)의 자기 이력을 남깁니다. 상대가 "못 받았다"고 하는데 발신 측이 `03`이라면, 12로 넘어가지 못한 tRFC 큐를 먼저 의심합니다. 상태 레코드의 `TID`(트랜잭션 ID)를 들고 SM58에서 해당 LUW를 찾고, RFC 대상(SM59)과 포트(WE21)를 확인한 뒤, 필요하면 SM58에서 LUW를 다시 실행하거나 RSARFCEX를 실행합니다.

### 3.2 아웃바운드 상태 코드 정리

| 코드 | SAP 영문 텍스트 | 의미와 분류 | 먼저 확인할 것 |
|---|---|---|---|
| 01 | IDoc created | IDoc 생성(시작) | 생성 이후 다음 단계 진행 여부 |
| 02 | Error passing data to port | 포트로 데이터 전달 오류(오류) | 상태 레코드 메시지, WE21 포트, SM59 RFC 대상, SM58 tRFC |
| 03 | Data passed to port OK | 포트로 데이터 전달 성공(성공) | 수신 시스템 확인, tRFC면 SM58와 BD75 |
| 04 | Error within control information of EDI subsystem | EDI 서브시스템 제어 정보 오류(오류) | EDI 서브시스템 설정 |
| 05 | Error during translation | 변환 오류(오류) | 변환 규칙과 매핑 |
| 06 | Translation OK | 변환 성공(성공) | 다음 단계 |
| 07 | Error during syntax check | 구문 검사 오류(오류, EDI 서브시스템) | 구문 규칙 |
| 08 | Syntax check OK | 구문 검사 성공(성공) | 다음 단계 |
| 09 | Error during interchange handling | 교환 처리 오류(오류) | 교환 처리 설정 |
| 10 | Interchange handling OK | 교환 처리 성공(성공) | 다음 단계 |
| 11 | Error during dispatch | 디스패치 오류(오류) | 디스패치 설정 |
| 12 | Dispatch OK | 디스패치 확인 완료(성공) | 발신 측 표준 종료 상태 |
| 13 | Retransmission OK | 재전송 성공(성공) | 다음 단계 |
| 14 | Interchange acknowledgment positive | 교환 승인 긍정(성공) | 다음 단계 |
| 15 | Interchange acknowledgment negative | 교환 승인 부정(경고) | 상대 오류 확인 |
| 16 | Functional acknowledgment positive | 기능 승인 긍정(성공) | 다음 단계 |
| 17 | Functional acknowledgment negative | 기능 승인 부정(경고) | 수신 측 애플리케이션 오류 확인 |
| 18 | Triggering EDI subsystem OK | EDI 서브시스템 기동 성공(성공) | 다음 단계 |
| 19 | Data passed to port for test OK | 테스트 포트 전달 성공(테스트) | 테스트 여부 |
| 20 | Error triggering EDI subsystem | EDI 서브시스템 기동 오류(오류) | 서브시스템 설정 |
| 21 | Error passing data for test | 테스트 데이터 전달 오류(오류) | 테스트 설정 |
| 22 | Dispatch OK, acknowledgment still due | 디스패치 완료, 승인 대기(성공) | 승인 도착 여부 |
| 23 | Error during retransmission | 재전송 오류(오류) | 재전송 설정 |
| 24 | Control information of EDI subsystem OK | EDI 서브시스템 제어 정보 정상(성공) | 다음 단계 |
| 25 | Processing despite syntax error (outbound) | 구문 오류에도 처리(경고) | 처리 결과 확인 |
| 26 | Error during syntax check of IDoc (outbound) | 아웃바운드 구문 검사 오류(오류) | IDoc 타입·세그먼트 구조, RBDSYNER |
| 27 | Error in dispatch level (ALE service) | 디스패치 수준 ALE 오류(오류) | ALE 설정 |
| 29 | Error in ALE service | ALE 서비스 오류(오류) | WE20 아웃바운드 파라미터, BD64 분배 모델 |
| 30 | IDoc ready for dispatch (ALE service) | 디스패치 대기(대기) | 아웃바운드 처리 모드 4, RSEOUT00·WE14, SM37 |
| 31 | Error, no further processing | 오류, 추가 처리 없음(종료) | 누가 왜 닫았는지, 삭제 지시자 여부 |
| 32 | IDoc was edited | 편집된 IDoc(경고) | 편집본 재처리(RBDAGAIE, BD87) |
| 33 | Original of an IDoc which was edited | 편집 전 원본(정보) | 감사 추적용, 처리 불가 |
| 34 | Error in control record of IDoc | IDoc 컨트롤 레코드 오류(오류) | 컨트롤 레코드 필드 |
| 35 | IDoc reloaded from archive | 아카이브에서 재로드(정보) | 처리 불가 |
| 36 | Electronic signature not performed (timeout) | 전자 서명 미수행(시간 초과, 오류) | 서명 설정 |
| 37 | Error when adding IDoc | IDoc 추가 오류(오류) | 생성 로직 |
| 38 | IDoc archived | 아카이브됨(정보) | 조치 없음 |
| 39 | IDoc is in the target system (ALE service) | 대상 시스템에 도착(성공) | 수신 측 처리 확인 |
| 40 | Application document not created in target system | 대상 시스템에서 문서 미생성(오류) | 수신 측 상태 확인 |
| 41 | Application document created in target system | 대상 시스템에서 문서 생성(성공) | 수신 측 문서 확인 |
| 42 | IDoc was created by test transaction | 테스트 트랜잭션 생성(정보) | 테스트 여부 |

04~24는 주로 EDI 서브시스템(번역, 교환 처리, 디스패치, 교환·기능 승인)을 쓰는 환경에서 보이는 코드입니다. ALE(tRFC) 중심 환경에서는 `01`, `30`, `03`, `12`, `02`, `26`, `29`, `31`을 가장 자주 만나게 됩니다. 푸시형 EDI(AS2, VAN 등)와 ALE가 섞여 있으면 같은 IDoc이 03 → 12 → 16/17처럼 여러 코드를 거칠 수 있으므로, 어느 계층 코드인지 `TEDS1-LAYER`로 함께 보면 해석이 쉽습니다.

### 3.3 30에 머무는 이유: 수집 모드와 디스패치 작업

SAP Library의 Processing Technical IDoc Errors 문서는 상태 30이 표준적으로는 아웃바운드 처리 모드 4(수집)에서 발생한다고 설명합니다. 즉시 전송 모드(모드 2)인데도 30에 머문다면, 파트너 프로파일의 아웃바운드 파라미터가 메시지 타입과 맞는지, BD64 분배 모델에 수신자가 있는지, RSEOUT00 작업이 실제로 이 파트너와 메시지 타입을 선택하는지(SM37 작업 로그와 변형)를 봅니다. 커스텀 IDoc 생성 프로그램이 MASTER_IDOC_DISTRIBUTE를 호출한 뒤 커밋·디큐 문제로 30에 남는 사례는 SAP Note 1575852 같은 자료에서 다뤄집니다.

수동으로 보낼 때는 WE14(아웃바운드 IDoc 처리)나 BD87의 Process 기능을 쓰고, 주기 운영은 RSEOUT00을 메시지 타입·파트너별 변형으로 나눠 백그라운드 작업에 거는 방식이 일반적입니다.

### 3.4 03에 머무는 이유: tRFC 계층을 봅니다

03은 "데이터를 포트에 넘겼다"는 상태입니다. 이 상태에서 12로 넘어가지 않는다면 전송 자체가 아직 확인되지 않았다는 뜻이므로 SM58의 tRFC 큐를 봅니다. SM58에 실패한 LUW가 있으면 상태 메시지와 RFC 대상(SM59)을 확인하고, 원인이 풀린 뒤 LUW를 다시 실행합니다. BD75(RBDMOIND)는 03 상태의 IDoc 중 tRFC 통신이 정상 완료된 것을 12로 바꿔 주는 프로그램이므로, 03과 12의 차이를 이해하지 못한 채 상태만 12로 바꾸려 하면 안 됩니다.

**03 상태의 IDoc을 무작정 30으로 되돌려 다시 보내는 것도 위험합니다.** 수신 시스템에 이미 도착했는데 발신 측 큐만 실패한 경우라면 중복 문서가 생길 수 있습니다. 먼저 수신 측과 미들웨어 로그를 확인하고, 정말로 전송되지 않았을 때만 재전송합니다.

### 3.5 02, 26, 29, 31: 아웃바운드 오류의 네 갈래

- `02`: 포트로 데이터를 넘기다 실패했습니다. 상태 레코드 메시지와 WE21 포트, SM59 RFC 대상, SM58 tRFC 큐를 확인합니다. 원인을 고친 뒤 BD83(RBDAGAIN)이나 BD87로 재처리하면 30을 거쳐 다시 디스패치됩니다.
- `29`: ALE 서비스 오류입니다. WE20 아웃바운드 파트너 프로파일에 해당 메시지 타입의 파라미터가 없거나 비활성인 경우가 전형적이고, BD64 분배 모델도 함께 봅니다. 원인 수정 후 BD83(RBDAGAIN)로 재처리합니다.
- `26`: 아웃바운드 구문 검사 오류입니다. 세그먼트 구조가 IDoc 타입 정의와 맞지 않거나 필수 세그먼트·필드가 빠진 경우입니다. 보통은 생성 로직을 고치는 것이 원칙이고, 불가피하면 RBDSYNER(RBDSYNEI, RBDSYNEO)로 구문 오류에도 처리할 수 있지만 데이터 품질 문제를 남길 수 있습니다.
- `31`: 오류, 추가 처리 없음입니다. 인바운드의 68에 해당하는 종료 상태로, 누군가 닫았거나 삭제 지시자를 설정한 것입니다. 02나 29처럼 "고치면 되는 오류"로 취급하지 말고, 닫힌 이유와 대체 전송이 있었는지 확인합니다.

---

## 4. WE02·WE05·WE09로 진단하기: 51의 원인을 한 문장으로 말할 수 있을 때까지

### 4.1 진단 도구의 역할을 구분합니다

| 도구 | 정식 이름과 역할 | 언제 쓰나 | 주의점 |
|---|---|---|---|
| WE02 | Display IDoc. IDoc 하나를 트리로 열어 컨트롤 레코드, 데이터 레코드, 상태 레코드와 롱텍스트를 봄 | 오류 IDoc 하나의 원인을 읽을 때 | 목록보다 개별 상세 확인용 |
| WE05 | IDoc Lists. 기간, 방향, 상태, 메시지 타입, 파트너로 목록 조회 | 오류 큐를 훑고 건수를 셀 때 | 상태 코드만으로 방향을 오해하지 않기 |
| WE09 | IDoc 검색. 세그먼트 필드 내용으로 검색 | 구매오더 번호 같은 비즈니스 키로 IDoc을 찾을 때 | 세그먼트 구조를 알아야 함 |
| BD87 | Status Monitor for ALE Messages. 상태별로 묶어 보여 주고 재처리(Process) | 원인을 고친 뒤 특정 IDoc 재처리 | 노드 전체 처리 시 대량 처리 주의 |
| WE19 | Test tool. 기존 IDoc이나 IDoc 타입으로 복사본을 만들어 수정·실행 | 수정안을 테스트하거나 함수 모듈을 디버깅할 때 | 새 IDoc 번호 생성, 운영에서는 실제 게시 위험 |
| WE20 | Partner profiles. 인바운드·아웃바운드 처리 모드와 프로세스 코드 | 56, 64, 30, 29의 원인 확인 | 운영 변경은 테스트 클라이언트와 이송 |
| WE21 | Ports. tRFC, 파일 등 포트 정의 | 02, 03 관련 전송 경로 확인 | RFC 대상은 SM59와 함께 |
| SM58 | tRFC 큐. 실패한 LUW 확인과 재실행 | 03에서 12로 안 넘어갈 때, 02 오류 | 재실행 전 수신 측 중복 확인 |
| SM59 | RFC 대상 설정과 연결 테스트 | 02, 통신 오류 | 권한 확인 |
| SMQ1, SMQ2 | 아웃바운드·인바운드 qRFC 큐 | 75 상태, 큐 정체 | 큐를 막는 첫 LUW 확인 |
| SM37 | 백그라운드 작업 | RBDAPP01, RSEOUT00, RBDMANI2 작업 확인 | 변형과 실행 로그 확인 |
| SLG1 | 애플리케이션 로그 | 상태 롱텍스트가 짧거나 일반적일 때 | 객체·사용자·시간으로 좁히기 |
| ST22 | ABAP 덤프 분석 | 51 처리 중 덤프가 의심될 때 | 덤프 시각과 사용자 확인 |

### 4.2 상태 레코드에서 읽어야 할 필드

| 필드 | 의미 | 읽는 법과 주의 |
|---|---|---|
| STATUS | 상태 코드(두 자리) | 방향과 함께 해석 |
| LOGDAT, LOGTIM | 상태 레코드 기록 시각 | 전후 상태 레코드와 시간 순서 비교 |
| UNAME | 처리한 사용자 또는 백그라운드 사용자 | 수동 처리인지 자동 처리인지 구분 |
| STATXT | 상태 텍스트(70자) | 잘릴 수 있으므로 롱텍스트 확인 |
| STAMID, STAMNO | 상태 메시지 클래스와 번호 | SE91 메시지 원문 확인, 같은 오류 반복 검색에 유용 |
| STAPA1~4 | 메시지 변수 | 어떤 객체·값이 문제인지 해석 |
| STATYP | 메시지 유형(A, W, E, S, I) | 오류(E)인지 경고(W)인지 구분 |
| APPL_LOG | 애플리케이션 로그 ID | SLG1에서 상세 로그 조회 |
| TID | tRFC 트랜잭션 ID | SM58에서 해당 LUW 찾기 |
| COUNTR | 상태 레코드 순번 | 최신 레코드는 값이 가장 큼 |

**상태 레코드의 메시지는 51의 원인을 문장 하나로 만들 수 있을 때까지 읽습니다.** "마스터 데이터 문제"처럼 뭉뚱그리지 말고 "플랜트 1000에 자재 12345가 확장되지 않아 판매오더 게시가 실패했다" 수준으로 정리하면, 비즈니스 담당자에게 요청할 일이 명확해지고 재처리 후 같은 오류가 다시 나올지도 예측할 수 있습니다.

### 4.3 51 오류의 흔한 원인과 첫 확인 대상

| 원인 범주 | 흔한 징후와 예시 메시지 | 첫 확인 대상 |
|---|---|---|
| 마스터 데이터 누락 | 고객·공급업체·비즈니스 파트너 없음, 자재가 플랜트에 확장되지 않음 | WE02 롱텍스트의 파트너·자재 번호, 해당 마스터 조회 |
| 회계·게시 기간 | 게시 기간이 열려 있지 않음(예: 2026/12 마감) | 회계기간 설정(예: OB52), 회사 코드 |
| 객체 잠금 | 다른 프로세스가 문서를 잠그고 있음 | 잠금 사용자·프로세스, 시간이 지나면 재처리(RBDMANI2)로 풀리는 유형 |
| 중복 문서 | 같은 참조의 문서가 이미 있음 | 참조 번호·IDoc 번호로 기존 문서 검색, 수동 게시 여부 |
| 설정·커스터마이징 | 세금 코드, 가격 조건, 계정 결정, 이동 유형 오류 | 관련 설정과 이송 이력 |
| 권한·프로세스 코드 | 함수 모듈 호출 권한 없음, 프로세스 코드 불일치(63과 연결) | WE20, WE42, WE57, 사용자 권한 |
| 커스텀 검증 | Z 함수 모듈의 검증 규칙 또는 덤프 | SLG1, ST22, 테스트 클라이언트에서 WE19로 디버깅 |

### 4.4 표로 51 IDoc 모아 보기

현장에서는 WE05 선택 화면(방향 2, 상태 51, 메시지 타입, 기간)이나 BD87이 먼저입니다. 대량 추출이나 리포트가 필요할 때는 SE16에서 `EDIDC`(DIRECT = '2', STATUS = '51', CREDAT 기간)와 `EDIDS`(DOCNUM 기준, STATUS = '51')를 보거나, 아래 ABAP 예시처럼 두 테이블을 조인할 수 있습니다.

```abap
* 51 상태 인바운드 IDoc과 그 51 상태 레코드를 조회하는 예시 (ABAP 7.40+)
* 같은 IDoc에 51 레코드가 여러 개 있으면 COUNTR가 큰 줄이 최신입니다.
* p_from, p_to는 조회 기간(예: 최근 7일)을 담은 변수입니다.
SELECT c~docnum, c~mestyp, c~sndprn, c~rcvprn, c~credat,
       s~counter, s~logdat, s~logtim, s~statyp,
       s~stamid, s~stamno, s~stapa1, s~stapa2, s~statxt
  FROM edidc AS c
  INNER JOIN edids AS s ON s~docnum = c~docnum
  WHERE c~direct = '2'
    AND c~status = '51'
    AND c~credat BETWEEN @p_from AND @p_to
    AND s~status = '51'
  ORDER BY c~docnum, s~counter DESCENDING
  INTO TABLE @DATA(lt_status).
```

이 쿼리는 설명용 예시입니다. `EDID4`의 세그먼트 본문은 용량이 크므로 필요한 IDoc에만 조인하고, 운영에서는 먼저 WE05와 BD87의 표준 목록으로 건수를 확인하는 편이 안전합니다. 상태 코드 설명은 `TEDS1`을 SE16으로 조회하면 되고, 같은 메시지 클래스·번호(`STAMID`, `STAMNO`)로 `EDIDS`를 검색하면 같은 원인의 IDoc을 한 번에 찾을 수 있습니다.

---

## 5. 재처리 도구 지도: BD87을 중심으로 고르고, 대량은 프로그램으로

### 5.1 BD87은 상태에 맞는 처리를 대신 호출합니다

BD87(Status Monitor for ALE Messages, 프로그램 RBDMON00)은 생성일, 상태, 메시지 타입, 파트너로 IDoc을 골라 상태별 트리로 보여 줍니다. 노드나 개별 IDoc을 선택해 Process를 누르면 상태에 맞는 처리를 실행합니다.

- `51` 인바운드: 인바운드 함수 모듈을 다시 호출해 게시를 시도합니다. RBDMANI2 계열 처리가 연결됩니다.
- `64` 인바운드: 애플리케이션 전달을 시작합니다. RBDAPP01이 하는 일과 같습니다.
- `30` 아웃바운드: 포트로 디스패치합니다. RSEOUT00이 하는 일과 같습니다.
- 결과 목록에는 처리 전 상태와 처리 후 상태가 함께 표시되므로, 성공은 53(인바운드) 또는 03(아웃바운드)으로 넘어갔는지로 확인합니다.

BD87이 모든 오류를 처리해 주는 것은 아닙니다. **최종 상태로 끝난 IDoc(인바운드 `53`, `68`, 아웃바운드 `31`, `33` 등)은 재처리 대상이 아닙니다.** 통신 계층(tRFC, qRFC)에서 막힌 문제는 BD87에서 해결되지 않을 수 있으므로 SM58, SMQ1, SMQ2와 BD83(아웃바운드 기술 오류)을 함께 봐야 합니다. 또한 트리의 노드 전체에 Process를 누르면 수천 건이 한 번에 재처리될 수 있으므로, 선택을 좁히거나 "제한 및 처리(Restrict and Process)"로 나눠 처리하고, 처음에는 소량으로 결과를 확인합니다.

### 5.2 상태별 표준 재처리 프로그램

| 프로그램 | 트랜잭션 | 대상 상태 | 하는 일 | 주의점 |
|---|---|---|---|---|
| RBDMANI2 | BD87 내부 호출, SE38, SM36 | 51 (SAP Library Error Handling은 63도 언급) | 인바운드 미게시 IDoc을 다시 게시 | 상태 코드 선택 파라미터가 없음, 실패마다 51 레코드 추가, 메시지 클래스·번호로 제한 |
| RBDMANIN | BD73 | 51 | RBDMANI2를 감싼 재처리 프로그램 | RBDMANI2와 같은 주의 |
| RBDAPP01 | BD20 | 64 (직렬화 대기 66도 선행 처리 후 진행) | 인바운드 IDoc을 애플리케이션에 전달 | WE20 인바운드 모드와 작업 변형 확인 |
| RSEOUT00 | WE14 | 30 | 아웃바운드 IDoc을 포트로 디스패치 | 수집 모드에서 파트너·메시지 타입별 변형으로 작업 |
| RBDAGAIN | BD83 | 02, 04, 05, 25, 29 | 아웃바운드 오류 IDoc 재처리 | 포트·RFC·파트너 프로파일 원인을 먼저 수정 |
| RBDAGAI2 | BD84 | 56, 61, 63, 65 | 인바운드 ALE 오류 IDoc 재처리 | 파트너 프로파일·프로세스 코드 수정 후 |
| RBDSYNER | BD87, SE38 | 60(인바운드), 26(아웃바운드) | 구문 오류에도 처리 | 구조 오류는 발신 측 수정이 원칙 |
| RBDAGAIE | BD87, SE38 | 69, 32 | 편집된 IDoc 재처리 | 편집 내용이 비즈니스와 맞는지 확인 |
| RBDMOIND | BD75 | 03에서 12로 갱신 | tRFC 통신 완료 반영 | 재전송이 아니라 상태 확인 |
| RC1_IDOC_SET_STATUS | SE38, SA38 | 상태 변경 | 68로 닫기, 64·30으로 되돌리기 | 운영에서 신중, 테스트 플래그, 53 위조 금지 |

이 표의 프로그램 이름과 대상 상태는 공개된 SAP 문서와 자료를 정리한 것이며, 릴리스에 따라 일부 차이가 있을 수 있습니다. 예를 들어 SAP Library의 Error Handling 문서는 RBDMANI2가 상태 51뿐 아니라 63(Error passing IDoc to application) 재게시에도 쓰인다고 설명합니다. 운영 작업을 만들기 전에 SE38과 SE93에서 프로그램 이름과 트랜잭션 연결을 한 번 확인하는 편이 좋습니다.

### 5.3 RBDMANI2를 백그라운드로 돌릴 때의 함정

RBDMANI2는 상태 코드를 직접 고르는 파라미터가 없는 것으로 알려져 있습니다. 즉 "51 전체"를 대상으로 하므로, 메시지 클래스와 메시지 번호(`STAMID`, `STAMNO`) 또는 메시지 타입·파트너·생성일로 범위를 좁히지 않으면 영원히 해결되지 않는 비즈니스 오류까지 주기적으로 다시 시도하게 됩니다. 생성일 조건도 "오늘"이나 "최근 N일"처럼 동적으로 걸어 오래된 IDoc을 계속 재시도하지 않게 하는 편이 좋습니다. 범위를 좁히지 않으면 다음 두 가지 부작용이 생깁니다.

- 실패할 때마다 51 상태 레코드가 한 줄씩 추가되어 상태 이력이 길어지고, WE02 화면에서 진짜 원인이 묻힙니다. 시도 횟수가 늘수록 처리 시간도 길어집니다. SAP Note 2524675(Long processing time when processing IDocs in status 51)를 인용한 자료처럼 오래된 IDoc의 정리·아카이브가 함께 필요하다는 안내도 있습니다.
- 잠금 때문에 일시적으로 실패한 IDoc만 주기 재처리 대상으로 삼는 것이 안전합니다. 마스터 데이터 누락처럼 원인이 남아 있는 오류는 아무리 돌려도 51로 돌아옵니다.

SAP KBA 2338156("RBDMANI2 not reprocessing Status 51 iDocs")처럼 일부 51 IDoc이 RBDMANI2에 잡히지 않는 사례도 공개 요약에 있습니다. 대량 재처리는 작업 로그와 결과 목록을 확인하고, 필요하면 메시지 타입별로 작업을 나눕니다.

### 5.4 재처리 전에 반드시 확인할 것

> 51 IDoc을 다시 처리하기 전에 "원인을 한 문장으로 말할 수 있는가", "같은 문서가 이미 만들어지지 않았는가" 두 가지를 먼저 확인합니다. 둘 중 하나라도 답이 없으면 재처리하지 말고 확인부터 합니다.

1. 상태 레코드 롱텍스트와 SLG1로 원인을 한 문장으로 정리합니다.
2. 원인을 수정합니다. 마스터 데이터·설정은 올바른 클라이언트와 이송 절차로 고칩니다.
3. 같은 비즈니스 문서가 이미 있는지 확인합니다. 기다리는 동안 담당자가 수동으로 게시했거나, WE19 테스트로 문서가 생겼거나, 이전 재처리에서 부분 성공했을 수 있습니다.
4. 문서가 이미 있거나 처리가 필요 없으면 재처리하지 말고 68로 닫은 뒤 대체 문서 번호를 기록합니다.
5. 문서가 없으면 BD87에서 개별 또는 소량으로 재처리하고, 새 상태가 53인지와 생성된 문서 1건을 확인합니다.
6. 대량은 메시지 타입·파트너·메시지 클래스·번호로 제한한 백그라운드 작업(RBDMANI2, RBDAPP01 등)으로 돌리고, WE05에서 오류 큐가 비었는지 다시 조회합니다.

---

## 6. WE19로 복사본을 수정해 재현하기

### 6.1 WE19는 원본을 건드리지 않고 새 IDoc을 만듭니다

SAP Library의 Test Tool 문서에 따르면 WE19는 IDoc을 수동으로 만들어 인바운드 또는 아웃바운드 처리를 실행하는 도구입니다. 기존 IDoc을 템플릿으로 쓰거나 IDoc 타입·메시지 타입에서 시작할 수 있고, 세그먼트를 추가·수정한 뒤 표준 인바운드 처리(파트너 프로파일 확인 포함)로 보내거나 인바운드 함수 모듈을 직접 호출할 수 있습니다. 아웃바운드 테스트도 같은 방식으로 합니다.

중요한 점이 있습니다. **WE19는 실행할 때마다 새 IDoc 번호를 만듭니다.** 원본 IDoc은 그대로 남고, 새 IDoc이 표준 인바운드 처리를 타면서 실제 게시까지 진행됩니다. 그래서 WE19는 "수정하면 되는지 확인하는 실험실"이지, 원본 51을 고쳐 주는 도구가 아닙니다.

### 6.2 WE19로 51 오류 검증하기

1. WE19를 실행하고 기존 IDoc 번호를 넣어 실행합니다. 컨트롤 레코드와 세그먼트가 트리로 열립니다.
2. 컨트롤 레코드의 파트너 번호, 파트너 타입, 메시지 타입, 기본 타입이 WE20의 인바운드 파트너 프로파일과 맞는지 확인합니다. 표준 인바운드 처리는 이 값으로 프로파일을 찾습니다.
3. 오류가 난 세그먼트를 더블클릭해 값을 고칩니다. 예를 들어 잘못된 납품처, 확장되지 않은 플랜트, 잘못된 자재 번호를 바꿉니다.
4. "표준 인바운드(Standard inbound)"를 실행합니다. 새 IDoc 번호가 만들어지고 실제로 처리됩니다. 함수 모듈을 직접 호출해 디버거로 들어가고 싶다면 인바운드 함수 모듈 경로와 디버깅 옵션을 사용합니다.
5. 새 IDoc 번호를 WE02에서 열어 결과를 봅니다. 53이면 생성된 문서 번호와 문서를 확인하고, 51이면 새 상태 레코드의 메시지로 수정이 충분했는지 판단합니다.
6. 새 IDoc이 문서를 만들었다면 원본 51 IDoc을 다시 처리하면 안 됩니다. 원본은 68로 닫고 새 IDoc 번호와 생성된 문서 번호를 기록합니다. 반대로 원본을 고쳐 재처리하는 방향을 택했다면, WE19로 만든 문서를 먼저 정리해야 합니다.

### 6.3 운영 시스템에서 WE19를 쓸 때의 위험

> WE19는 운영 시스템에서도 실제 문서를 만들 수 있습니다. 운영에서 쓰려면 테스트 클라이언트에서 먼저 검증하고, 비즈니스 담당자와 결과를 공유한 뒤, 권한을 제한해 최소한으로 사용합니다.

WE19 실행 결과로 새 IDoc이 53으로 끝나면 판매오더나 인보이스 같은 문서가 하나 더 생긴 것입니다. 원본 51을 그대로 두고 나중에 누군가 BD87로 재처리하면 같은 문서가 두 장 생깁니다. 그래서 운영에서 WE19를 쓴 뒤에는 원본 IDoc을 68로 닫는 등의 후속 조치와 기록이 반드시 따라야 합니다. WE19를 운영 사용자 권한에서 빼 두는 것이 가장 안전하다는 안내도 있습니다.

### 6.4 IDoc을 직접 편집하면 69와 70이 생깁니다

WE02나 WE05에서 IDoc을 편집(수정)하면 편집본이 새 IDoc으로 저장됩니다. 인바운드는 편집본이 `69`(IDoc was edited), 원본이 `70`(Original of an IDoc which was edited)이 되고, 아웃바운드는 편집본 `32`, 원본 `33`이 됩니다. 원본 70과 33은 감사 추적용으로 남고 처리할 수 없습니다. 편집본 69와 32는 BD87이나 RBDAGAIE로 다시 처리할 수 있습니다.

다만 릴리스와 상황에 따라 69 상태를 바로 처리하지 못하고 재처리 가능 상태(인바운드 64, 아웃바운드 30)로 되돌린 뒤 처리해야 하는 사례가 있습니다. 이때는 SE38에서 RC1_IDOC_SET_STATUS로 상태를 되돌리고 BD87이나 RBDAPP01·RSEOUT00으로 처리합니다. 편집은 파트너가 보낸 원본 데이터와 다른 내용으로 문서를 만들 수 있으므로, 편집 사유와 승인 근거를 남기고 가급적이면 파트너 측 원본을 고쳐 다시 받는 편이 낫습니다.

---

## 7. 상태 68로 닫기: 재처리하지 않을 결정을 기록합니다

### 7.1 68은 "고쳤다"가 아니라 "더 처리하지 않는다"는 결정입니다

인바운드 `68`(Error, no further processing)은 IDoc을 다시 처리하지 않겠다고 닫은 종료 상태입니다. SAP 문서는 오류를 고칠 수 없을 때 IDoc을 삭제 지시(또는 종료)할 수 있다고 설명하고, 데이터 에이징 관점에서도 68은 더 이상 처리할 수 있는 상태가 아닙니다. 아웃바운드에는 같은 역할의 `31`이 있습니다.

문제는 68이 종종 "해결됨"처럼 보인다는 점입니다. **51이 조용히 68로 바뀌면 모니터링 오류 건수는 줄지만, 그 IDoc이 담고 있던 주문이나 인보이스는 영영 게시되지 않았을 수 있습니다.** 51이 68이 된 것을 발견하면 누가, 언제, 왜 닫았는지와 그 문서가 다른 경로로 처리됐는지(수동 게시, 대체 IDoc, 다른 시스템 전송)를 먼저 확인합니다.

### 7.2 닫는 방법과 되돌리는 방법

- BD87 목록에서 삭제 지시자를 설정하거나 "제한 및 처리(Restrict and Process)" 기능을 사용하면 해당 인바운드 IDoc이 68로 바뀝니다.
- 건수가 많으면 SE38에서 `RC1_IDOC_SET_STATUS`를 실행해 현재 상태 51, 새 상태 68로 일괄 변경합니다. 이 프로그램은 테스트 플래그가 있어 먼저 테스트로 대상 건수를 확인할 수 있습니다. 운영에서 실행하기 전에 대상 IDoc 번호 범위를 좁히고, 건수가 기대한 수와 맞는지 확인합니다.
- 물리 삭제는 WE11(프로그램 RSETESTD)로 가능하지만 감사 추적을 남기지 않으므로 운영에서는 지양하고, 보관이 필요하면 아카이브(SARA 등)로 옮겨 `73` 상태로 만듭니다.
- 닫은 68을 다시 살려야 한다면 `RC1_IDOC_SET_STATUS`로 인바운드 64(아웃바운드 30)로 되돌린 뒤 BD87, RBDAPP01, RSEOUT00으로 처리합니다. 이때도 대체 문서가 없는지 먼저 확인합니다.
- 53을 사람이 직접 넣어 닫는 일은 절대 하지 않습니다. 53은 "문서가 게시됐다"는 거짓 정보가 되어 모니터링과 감사, 후속 인터페이스가 모두 잘못 판단합니다. 닫을 거라면 68입니다.

### 7.3 닫기 결정을 기록하는 방법

| 상황 | 선택 | 기록할 내용 |
|---|---|---|
| 원인을 고칠 수 있고 문서가 없음 | 재처리 | 원인, 수정 내용, 재처리한 사람과 시각, 새 상태 |
| 기다리는 동안 담당자가 수동 게시함 | 68 | 대체 문서 번호, 게시한 사람, 게시 시각 |
| 파트너가 같은 데이터를 중복 전송함 | 68 | 원본 IDoc 번호, 중복 사유 |
| 데이터가 잘못되어 파트너가 재전송할 예정 | 68 | 재전송 요청 번호와 회신 |
| 테스트·불필요한 데이터 | 68 또는 아카이브 | 테스트 출처, 처리자 |

---

## 8. 운영 체크리스트와 모니터링

### 8.1 매일 확인할 목록

| 점검 항목 | 트랜잭션 | 기준과 내용 |
|---|---|---|
| 인바운드 오류 | WE05(방향 2, 상태 51, 54, 56, 60, 63, 65) | 건수와 최초 발생 시각, 같은 STAMID·STAMNO로 묶어 원인 파악 |
| 인바운드 대기 | WE05(상태 64, 66, 75), SM37, SMQ2 | 64가 쌓이면 RBDAPP01 작업 변형 확인, 75는 큐 선행 LUW 확인 |
| 인바운드 종료 | WE05(상태 68) | "해결"로 세지 말고 닫힌 사유와 대체 문서 확인 |
| 아웃바운드 오류 | WE05(방향 1, 상태 02, 26, 29, 31) | 포트·RFC·파트너 프로파일 원인 확인 |
| 아웃바운드 대기 | WE05(상태 30), SM37 | RSEOUT00 작업과 수집 창 확인 |
| tRFC 지연 | SM58, BD75 | 03 상태가 오래 머물면 SM58 실패 LUW 확인 |
| 백그라운드 작업 | SM37 | RBDAPP01, RSEOUT00, RBDMANI2 작업 로그와 실행 주기 |
| 애플리케이션 상세 | SLG1, ST22 | 51의 상태 메시지가 짧거나 덤프가 의심될 때 |

### 8.2 알림 규칙에서 53을 오류로 넣지 않습니다

오류 알림은 빨간 상태(예: 인바운드 51, 54, 56, 60, 63, 65, 아웃바운드 02, 26, 29)와 대기 상태의 체류 시간(30, 64, 66, 75, 그리고 03이 SLA 시간 안에 12로 넘어가지 않는 경우)을 대상으로 만듭니다. **`53`, `03`, `12`는 성공 상태이므로 경보 대상이 아닙니다.** 68은 "처리 중 오류"가 아니라 "닫힘"이므로 건수 추이를 따로 보되, 급증하면 누군가 대량으로 닫았는지 확인합니다.

SAP Solution Manager의 IDoc 채널 문서도 백로그 모니터링 대상으로 64, 75 같은 중간 상태를 들고, 상태 경과 시간(Status Age)을 함께 보라고 안내합니다. 같은 원리의 알림을 쓰면 오류 건수만 보는 것보다 장애를 일찍 발견할 수 있습니다.

### 8.3 51 오류 대응 런북

1. WE05나 WE02에서 51 IDoc을 찾고 방향(2)과 메시지 타입, 파트너를 확인합니다.
2. 상태 레코드 롱텍스트와 SLG1에서 원인을 확인하고, 메시지 클래스·번호·파라미터를 기록합니다.
3. 마스터 데이터·설정·잠금 등 원인을 수정합니다. 잠금처럼 시간이 지나면 풀리는 원인은 재처리 대상으로 분류합니다.
4. 같은 문서가 이미 생성되지 않았는지 비즈니스 키로 검색합니다. 이미 있으면 68로 닫고 대체 문서를 기록합니다.
5. 문서가 없으면 BD87에서 개별 또는 소량으로 재처리하고, 결과 상태가 53인지와 문서 번호를 확인합니다.
6. 대량이면 원인별로 메시지 클래스·번호를 나눠 RBDMANI2를 제한적으로 실행하고, WE05에서 오류 큐가 비었는지 확인합니다.

### 8.4 자주 하는 실수

| 실수 | 왜 문제인지 | 올바른 방법 |
|---|---|---|
| 53을 오류로 집계 | 정상 게시된 IDoc을 오류로 세어 알림이 무의미해짐 | 53은 성공. 오류는 51, 56, 60, 63, 65 등 |
| 상태 코드만 보고 재처리 | 원인이 남아 있어 다시 51이 쌓임 | 상태 레코드 롱텍스트와 SLG1 먼저 확인 |
| 수동 게시 후 원본 재처리 | 같은 문서가 두 장 생김 | 문서 존재 확인 후 68로 닫기 |
| 같은 IDoc을 반복 재처리 | 51 상태 레코드 누적, 이력 혼탁 | 원인 수정 후 한 번에 처리, 실패 시 원인 재확인 |
| BD87 노드 전체 Process | 수천 건이 한 번에 처리됨 | 선택을 좁히거나 제한 및 처리 사용 |
| 운영에서 WE19 테스트 | 실제 문서가 생성됨 | 테스트 클라이언트 우선, 사용 후 원본 정리 |
| 03만 보고 수신 확인 | 수신 시스템 게시 여부는 모름 | SM58 tRFC와 수신 측 상태 확인 |
| 51을 53으로 수동 변경 | 감사·모니터링에 거짓 정보 | 닫을 때는 68 |
| 68을 해결로 간주 | 문서가 아예 게시되지 않았을 수 있음 | 대체 문서와 닫은 사유 확인 |

---

## 9. 정리: 상태 코드별 첫 행동

| 상태 코드 | 방향 | 한 줄 정리 | 첫 행동 |
|---|---|---|---|
| 53 | 인바운드 | 게시 성공(최종) | 생성 문서 확인 후 종료 |
| 51 | 인바운드 | 게시 실패 | 상태 레코드 롱텍스트와 SLG1로 원인 확인 |
| 52 | 인바운드 | 부분 게시 | 실패 항목 구분 |
| 56 | 인바운드 | 파트너 프로파일 문제로 오류 추가 | WE20와 컨트롤 레코드 확인 |
| 60 | 인바운드 | 구문 오류 | 구조와 필수 필드 확인 |
| 63 | 인바운드 | 애플리케이션 전달 오류 | 프로세스 코드와 함수 모듈 확인 |
| 64 | 인바운드 | 처리 대기 | RBDAPP01·BD20 작업과 변형 확인 |
| 68 | 인바운드 | 닫힘 | 닫은 사유와 대체 문서 확인 |
| 69 | 인바운드 | 편집본 | 원본 70 확인 후 편집본 처리 |
| 02 | 아웃바운드 | 포트 전달 오류 | 포트, SM59, SM58 확인 |
| 03 | 아웃바운드 | 포트 전달 성공 | 수신 시스템과 SM58 확인, BD75 |
| 12 | 아웃바운드 | 디스패치 확인 완료 | 발신 측 종료 |
| 26 | 아웃바운드 | 구문 오류 | 구조 확인, RBDSYNER 검토 |
| 29 | 아웃바운드 | ALE 서비스 오류 | WE20 아웃바운드 파라미터 확인 |
| 30 | 아웃바운드 | 디스패치 대기 | 수집 모드와 RSEOUT00 작업 확인 |

> 53은 성공, 51은 게시 실패, 68은 닫기 결정입니다. 51을 만나면 숫자를 고치기 전에 상태 레코드의 메시지로 원인을 한 문장으로 정리하고, 같은 문서가 이미 있는지 확인한 뒤에 BD87이나 제한된 백그라운드 작업으로 재처리합니다.

---

## 참고 자료

- SAP Help Portal, IDoc Statuses List: https://help.sap.com/docs/SUPPORT_CONTENT/abap/3353525129.html
- SAP Library, Error Handling (IDoc Interface/ALE): https://help.sap.com/docs/SAP_NETWEAVER_731_BW_ABAP/8f3819b0c24149b5959ab31070b64058/4ab0b2f4a19b6d83e10000000a42189c.html
- SAP Library, Test Tool (IDoc Interface/ALE): https://help.sap.com/doc/saphelp_aii710/7.1/en-US/dc/6b80f643d711d1893e0000e8323c4f/content.htm?no_cache=true
- SAP Library, Processing Technical IDoc Errors: https://help.sap.com/saphelp_SCM700_ehp02/helpdata/en/a9/cccb53ad377114e10000000a174cb4/content.htm?no_cache=true
- SAP Library, Checking Queue Status: https://help.sap.com/saphelp_gbt10/helpdata/en/48/c1642f425831ebe10000000a42189b/content.htm?no_cache=true
- SAP Support, IDoc Channel (Solution Manager 통합 모니터링): https://support.sap.com/ja/alm/solution-manager/expert-portal/monitoring-of-integration-scenarios/idoc-channel.html
- SAP KBA 3776338, ALE - IDoc Status Codes: https://userapps.support.sap.com/sap/support/knowledge/en/3776338
- SAP KBA 3485462, Reports used for re-processing failed IDocs: https://userapps.support.sap.com/sap/support/knowledge/en/3485462
- SAP KBA 2338156, RBDMANI2 not reprocessing Status 51 iDocs: https://userapps.support.sap.com/sap/support/knowledge/en/2338156
- SAP KBA 3804140, IDoc stuck in status 75: https://userapps.support.sap.com/sap/support/knowledge/en/3804140
- SAP KBA 3547363 (E0332 관련, 2차 자료에서 인용): https://userapps.support.sap.com/sap/support/knowledge/en/3547363
- SAP KBA 1916563 (E0333 관련, 2차 자료에서 인용): https://userapps.support.sap.com/sap/support/knowledge/en/1916563
- SAP Community, IDOC Status Codes: https://community.sap.com/t5/application-development-and-automation-discussions/idoc-status-codes/m-p/3323658
- SAP Community, IDOC status 51 and 52: https://community.sap.com/t5/application-development-and-automation-discussions/idoc-status-51-and-52/m-p/5078566
- SAP Community, Outbound IDOC Status from 03 to 12: https://community.sap.com/t5/application-development-and-automation-discussions/outbound-idoc-status-from-03-to-12/m-p/7838689
- SAP Community, How to use Transaction BD87 to reprocess failed IDocs: https://community.sap.com/t5/technology-blogs-by-members/how-to-use-transaction-bd87-to-reprocess-failed-idocs/ba-p/13641328
- SAP Community, Error: Idoc status 51 after status 53: https://community.sap.com/t5/application-development-and-automation-discussions/error-idoc-status-51-after-status-53/m-p/6097409
- SAP Community, IDoc Basics For Functional Consultants: https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/idoc-basics-for-functional-consultants/ba-p/13222458
- SAP Integration Hub, SAP iDoc Status Codes (Ultimate Guide): https://sapintegrationhub.com/sap-s4-hana/sap-idoc-status-codes-guide/
- SAP Integration Hub, Important SAP ALE/iDoc Processing Programs: https://sapintegrationhub.com/abap/ale-idoc/important-sap-ale-idoc-processing-programs/
- SAP Stack, IDOC Reprocess Reports: https://sapstack.com/idoc/idoc-reprocess-reports/
- Heiko Evermann, SAP IDoc tables EDIDC, EDID4, EDIDS: https://heikoevermann.com/sap-idoc-which-tables-are-used-to-store-it/
- SAP ABAP Datasheet, EDIDS status record fields: https://www.sapdatasheet.org/abap/tabl/edids.html
- SAP ABAP Datasheet, TEDS1 IDoc status values: https://www.sapdatasheet.org/abap/tabl/teds1.html
