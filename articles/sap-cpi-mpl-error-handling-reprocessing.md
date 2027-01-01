# [ERP 연동] SAP CPI 메시지 처리 로그(MPL) 오류 읽기와 재처리: 첨부·헤더·재시도 점검

SAP Cloud Integration(이하 SAP CPI)에서 연동이 실패하면 운영자는 Monitor 화면의 Message Processing Log(이하 MPL)부터 엽니다. 그런데 MPL의 상태가 `FAILED`인지 `RETRY`인지, `ESCALATED`인지에 따라 지금 해야 할 일이 전혀 다릅니다. 재시도가 예약된 메시지인데 다시 보내면 중복 전표가 생기고, 예외 서브프로세스가 잡아서 `COMPLETED`로 보이는 메시지에도 오류 흔적은 남아 있습니다.

게다가 로그 레벨이 `Error`이면 성공한 재시도조차 MPL에 기록되지 않고, 첨부(Attachment)는 하루 1 GB 한도를 넘으면 조용히 저장되지 않습니다. MPL을 "읽는 법"만 알아서는 부족하고, 로그가 어떤 조건에서 무엇을 남기고 남기지 않는지 함께 알아야 합니다.

본 아티클에서는 SAP Help Portal의 Cloud Integration 문서를 기준으로 MPL의 상태 8가지와 로그 레벨 5단계, Status·Properties·Logs·Attachments 탭에서 오류를 읽는 순서, Content Modifier와 Script로 헤더·첨부를 남기는 방법, JMS 큐와 Data Store, Idempotent Process Call, Exception Subprocess, Escalation을 조합한 재처리 설계, 그리고 Message Processing Logs OData API로 실패 메시지를 자동 점검하는 방법을 분석합니다.

이 글은 2027-01-02에 확인한 SAP Help Portal의 Cloud Integration 문서(Monitor Message Processing, Message Status, Setting Log Levels, Message Processing Log Text View, Message Processing Logs OData API, Applying the Retry Pattern, JMS Adapter, Data Store Operations, Idempotent Process Call, Exception Subprocess, Escalation Event, Persist Messages, Archiving Data 등)와 SAP KBA 공개 요약, SAP Business Accelerator Hub의 API 문서를 근거로 작성했습니다. 필자가 실제 SAP CPI 테넌트에서 오류를 재현하거나 부하를 측정한 수치는 없으며, 본문의 예시 요청과 응답은 문서에 나온 형식을 설명용으로 재구성한 것입니다. 수치와 기본값은 릴리스에 따라 달라질 수 있으므로 사용 중인 테넌트에서 한 번 더 확인해야 합니다. KBA 문서는 로그인이 필요한 전문 대신 공개된 제목과 요약만 확인했습니다.

이 블로그의 ERP 카테고리에는 이미 [SAP OData와 REST API 연동 패턴](https://find-marshmello.tistory.com/309), [SAP IDoc 오류 상태(51, 53 등)와 재처리](https://find-marshmello.tistory.com/318), [SAP CPI와 SAP RAP에 대한 명확한 개념 정리](https://find-marshmello.tistory.com/95), [SAP ERP 연동을 위한 비동기 전표 처리 시스템](https://find-marshmello.tistory.com/110), [SAP NetWeaver Gateway란?](https://find-marshmello.tistory.com/96)이 있습니다. 95번 글은 CPI의 개념, 309번 글은 OData와 REST 연동, 318번 글은 SAP 쪽 IDoc 상태와 재처리를 다루므로, 이 글은 SAP CPI가 메시지를 처리한 뒤 남기는 MPL과 그 MPL을 이용한 재처리에 초점을 맞춥니다. 기존 글은 수정하지 않았습니다.

---

## 1. MPL이 기록하는 것과 기록하지 않는 것

### 1.1 모니터링 화면의 구조: 목록, 속성, 로그, 첨부

SAP CPI의 Monitor 영역에서 **Monitor Message Processing** 타일을 열면 테넌트가 처리한 메시지 목록이 나옵니다. 필터는 Time, Status, Type, Package, Artifact, ID로 걸 수 있고, 목록은 한 번에 최대 **50건**씩 불러옵니다. 메시지 건수 집계는 목록 조회와 분리되어 백그라운드에서 계산되므로, 부하가 큰 시간대에는 건수 자리에 점 세 개가 표시되다가 집계가 실패해도 이미 불러온 목록은 보입니다. 시간 범위를 크게 잡으면 타임아웃이 날 수 있어서, 문서는 시간 범위를 분이나 시간 단위로 좁히라고 안내합니다.

목록에서 메시지 하나를 선택하면 오른쪽 상세 화면이 열리고 다음 탭을 볼 수 있습니다.

| 탭 | 보이는 내용 | 오류 분석에서의 쓰임 |
|---|---|---|
| Status | 처리 시간, COMPLETED가 아닐 때 마지막 오류 메시지 | 오류 문장을 가장 먼저 확인 |
| Properties | Message ID, Correlation ID, Application Message ID, Predecessor ID, Sender, Receiver, Application Message Type, Custom Status, 보존 기간 | 연관 메시지를 찾는 키 |
| Custom Header Properties | Script로 심은 이름/값 쌍 | 주문번호, 사업파트너 등 업무 키 검색 |
| Logs | Log Level, Runtime Node, 단계별 처리 로그(시각화/텍스트), 재시도 실행 목록 | 실패한 단계와 예외 원인 확인 |
| Attachments | MPL 첨부 파일 목록과 미리보기, 다운로드 | 요청/응답 원문과 디버그 자료 |
| Artifact Details | Artifact 이름, ID, Type, Package와 아티팩트 이동 링크 | 실제 배포된 iFlow 모델 확인 |

여기서 기억할 점은 **Status 탭의 마지막 오류 메시지는 MPL 헤더에 들어 있는 `LastError`를 사람이 읽기 좋게 보여 주는 것**이고, Properties 탭의 Sender, Receiver, Application Message ID, Application Message Type, Custom Status는 연동을 설계할 때 Content Modifier 등으로 넣지 않으면 비어 있다는 사실입니다. MPL이 모든 정보를 자동으로 채워 주지는 않습니다.

### 1.2 메시지 상태 8가지와 집계 상태

MPL의 상태는 "지금 재시도를 기다리는 중인가, 끝났는가, 사람이 손대야 하는가"를 알려 줍니다. SAP 문서의 **Message Status** 정의는 다음과 같습니다.

| 상태 | 의미 | 운영자가 먼저 판단할 것 |
|---|---|---|
| `COMPLETED` | 수신처에 메시지를 전달해 성공 | 예외 서브프로세스가 오류를 삼킨 경우도 있으니 LastError 확인 |
| `PROCESSING` | 현재 처리 중 | 오래 머무르면 처리 시간과 워커 상태 확인 |
| `RETRY` | 오류가 발생했고 자동 재시도가 시작됨 | 재시도 설정과 큐 상태 확인, 수동 재발송 금지 |
| `ESCALATED` | 오류가 발생했고 재시도가 시작되지 않음. 동기 메시지는 송신측에 오류가 반환됨 | Exception Subprocess와 Escalation 이벤트 확인 |
| `FAILED` | 전달하지 못했고 재시도도 불가능한 최종 실패 | 원인 고친 뒤 재처리 경로 준비 |
| `CANCELLED` | JMS 큐 항목을 수동 취소함 | 누가, 왜 취소했는지와 큐 상태 확인 |
| `DISCARDED` | 스케줄러(Timer)로 시작한 iFlow가 노드 장애 후 새 Message ID로 재시작되며 원래 로그가 이 상태가 됨 | 새 메시지가 정상 처리됐는지 확인 |
| `ABANDONED` | 처리가 중단됐거나 로그가 비정상적으로 오래 갱신되지 않음. 최종 상태가 아닐 수 있음 | 재배포·종료로 인한 중단인지, 재시도로 재개 가능한지 확인 |

주의할 점이 몇 가지 있습니다. iFlow를 재배포하거나 워커 노드를 정상 종료하면 진행 중이던 MPL은 즉시 `ABANDONED`가 되고, 재시도가 설정돼 있으면 처리가 재개될 수 있습니다. 반대로 워커 노드가 강제로 죽으면 비활성 시간이 지난 뒤 비동기 작업이 `ABANDONED`로 바꿉니다. Timer로 시작하는 iFlow는 노드 장애 후 다시 시작될 때 **새 Message ID**가 만들어지고 원래 ID의 MPL은 `DISCARDED`로 남습니다. `RETRY` 상태도 외부 브로커가 메시지를 전달한 뒤 제거한 경우에는 다시 전달을 시도하지 않으므로 MPL이 그대로 `RETRY`에 남을 수 있습니다.

집계(Aggregation)로 묶인 메시지의 MPL은 상태가 조금 다릅니다. 집계가 열려 있는 동안은 `PROCESSING`이 오래 유지될 수 있고, 집계가 끝난 뒤 실제 전송이 실패하면 `FAILED`, 재시도 중이면 `RETRY`가 됩니다. 집계를 쓰는 연동에서 메시지가 며칠째 `PROCESSING`이라고 해서 무조건 장애로 보면 안 됩니다.

### 1.3 로그 레벨 5단계: Info가 기본, Debug와 Trace는 기간 제한

로그 레벨은 iFlow별로 **Manage Integration Content**의 Log Configuration에서 정합니다. 레벨에 따라 MPL에 남는 정보의 양이 달라지고, 저장공간과 성능에도 영향을 줍니다.

| 레벨 | 기록하는 내용 | 기간과 한도 |
|---|---|---|
| `None` | 기록하지 않음, 모니터링에 표시되지 않음 | 아카이빙 대상에서도 제외 |
| `Error` | 실패한 실행만 기본 정보 기록, 실패 시 마지막 50단계 상세 유지 | MPL 첨부는 기록하지 않음 |
| `Info` | 기본 정보 기록, 헤더는 항상 표시, 실패 메시지는 마지막 50단계 상세 유지 | 기본값 |
| `Debug` | 모든 단계의 상세 정보 기록, 그래픽 UI에서 헤더와 추가 정보 조회 | 텍스트 뷰는 마지막 100단계까지만 표시, Cloud Foundry에서 만료 시간 24시간 고정 |
| `Trace` | 모든 단계 상세 정보와 메시지 내용까지 추적 | Trace 만료 기본 10분, 기록된 메시지 내용 보존 기본 1시간, 다운로드한 Trace 데이터가 10,000자를 넘으면 잘림 |

여기서 운영에 영향을 주는 조항이 하나 있습니다. **로그 레벨이 `Error`인 iFlow에서 재시도 시나리오가 돌면, 마지막 재시도가 성공해도 그 성공이 기록되지 않아 MPL의 전체 상태가 `RETRY`나 `FAILED`로 남습니다.** 메시지는 실제로 전달됐는데 모니터링만 실패처럼 보이므로, `Error` 레벨은 "성공 메시지는 기록하지 않겠다"는 목적에만 써야 하고 재시도가 있는 연동에서는 결과 해석에 주의해야 합니다.

로그 레벨을 바꾸면 **변경 이후 새로 만들어지는 메시지에만** 적용됩니다. 이미 처리 중인 메시지는 영향받지 않습니다. iFlow를 새 버전으로 배포하되 이전 버전을 삭제하지 않으면 로그 레벨 설정이 유지되지만, undeploy한 뒤 다시 deploy하면 새 iFlow로 취급되어 `Info`로 기록됩니다. Trace 레벨은 민감한 페이로드가 그대로 기록되고 Trace 데이터 다운로드가 10,000자에서 잘리므로, 개발·테스트 환경에서 짧게 켜고 끄는 용도로 쓰는 것이 안전합니다. 실제로 SAP 문서는 Trace와 Debug를 개발·테스트 환경에서만 쓰라고 권장합니다.

Script에서는 현재 메시지에 적용된 로그 레벨을 프로퍼티로 읽을 수 있습니다. `SAP_MPL_LogLevel_Internal`은 UI와 공개 OData API에서 보이는 모니터링 데이터의 레벨, `SAP_MPL_LogLevel_External`은 외부 로깅 시스템으로 보내는 레벨, `SAP_MPL_LogLevel_Overall`은 둘 중 높은 레벨입니다. 아래는 SAP 문서에 예시로 나온 Groovy 코드로, Trace나 Debug일 때만 첨부를 남기는 형태입니다.

```groovy
import com.sap.it.api.msglog.MessageLogFactory
import com.sap.gateway.ip.core.customdev.util.Message

def Message processData(Message message) {
    def logLevel = message.getProperty("SAP_MPL_LogLevel_Overall")
    def internal = message.getProperty("SAP_MPL_LogLevel_Internal")
    def external = message.getProperty("SAP_MPL_LogLevel_External")

    def messageLog = messageLogFactory.getMessageLog(message)
    messageLog.addCustomHeaderProperty("Log Level", logLevel)
    messageLog.addCustomHeaderProperty("Internal Log Level", internal)
    messageLog.addCustomHeaderProperty("External Log Level", external)

    if (logLevel == "DEBUG" || logLevel == "TRACE") {
        def body = message.getBody(java.lang.String)
        messageLog.addAttachmentAsString("Payload", body, "text/plain")
    }
    return message
}
```

또한 들어오는 메시지에 헤더 `SAP_MessageProcessingLogLevel`이 있으면 이번 교환을 그 레벨로 기록합니다. 허용 값은 `INFO`, `NONE`, `DEBUG`, `ERROR`이고 대소문자를 구분하지 않습니다. 이 헤더는 런타임이 채워 주는 값이 아니므로 "현재 설정된 레벨을 읽는 용도"로는 쓸 수 없습니다.

### 1.4 로그에 남는 값의 한계

MPL을 기대하는 것과 실제로 저장되는 값 사이에는 명시적인 한도가 있습니다. 장애 분석용으로 MPL만 믿고 설계하려면 이 한도를 먼저 알아야 합니다.

| 항목 | 한도 또는 동작 |
|---|---|
| MPL 문자열 값 | 1,000자에서 잘림 |
| MPL 프로퍼티 이름 | 100자에서 잘림 |
| `SAP_ApplicationID` 표시 | 앞 120자만 표시 |
| `SAP_MessageType` 표시 | 앞 100자만 표시 |
| Custom Status | 영숫자 40자 이내 |
| Trace 다운로드 데이터 | 헤더 값 크기와 교환 프로퍼티 합계가 10,000자를 넘으면 잘림 |
| `Info` 레벨의 실패 상세 | 마지막 50단계 |
| `Debug` 레벨의 텍스트 뷰 | 마지막 100단계 |
| 재시도 실행 목록 | 최대 50회까지 표시 |
| MPL 첨부 저장량 | 24시간당 1 GB |

특히 `SAP_ApplicationID`는 앞 120자만 보이므로 문서번호나 전표번호를 넣을 때 120자를 넘기지 않게 하고, Custom Status는 40자 제한이 있어 긴 오류 코드를 통째로 넣기보다 짧은 분류 코드로 쓰는 편이 좋습니다. MPL 프로퍼티 이름이 100자에서 잘리면 검색할 때 이름이 겹칠 수 있다는 점도 기억해야 합니다.

---

## 2. 오류를 읽는 순서: 상태, 마지막 오류, 단계 로그, 첨부

### 2.1 먼저 Status 탭의 마지막 오류와 MPL 헤더를 봅니다

메시지를 열면 Status 탭에서 처리 시간과 마지막 오류 문장을 먼저 봅니다. MPL을 텍스트 뷰로 열면 헤더에 문제를 판단할 수 있는 값들이 들어 있습니다.

| MPL 헤더 속성 | 의미 |
|---|---|
| `OverallStatus` | 처리의 최종 상태, 모니터링의 Status와 같은 값 |
| `IntermediateError` | 처리 중 오류가 있었거나(일시적이어도) 1분을 넘긴 경우 `true`, 이때 `LastError`가 함께 붙음 |
| `ChildCount` / `ChildrenCounter` | 현재 단계 번호와 전체 단계 수 |
| `ContextName` | iFlow 이름 |
| `MessageGuid` | 데이터베이스에서 메시지를 식별하는 키, OData API의 Message ID |
| `CorrelationId` | 같은 연동 시나리오에서 함께 처리되는 메시지를 묶는 ID |
| `Node` | 메시지를 처리한 노드의 호스트 이름 |
| `SenderId` / `ReceiverId` | 헤더로 정의한 경우에만 표시 |
| `LocalPredecessorId` / `LocalSuccessorId` | 앞뒤로 이어진 MPL의 ID(프로세스 직접 호출, 집계 등) |
| `TransactionId` | 처리 트랜잭션의 고유 ID, W3C `traceparent` 헤더가 있으면 그 trace ID와 연결됨 |

`IntermediateError`가 `true`라는 점은 "최종 상태는 성공이지만 중간에 오류가 있었다"는 뜻일 수 있습니다. 예를 들어 재시도 후 성공했거나, 예외 서브프로세스가 오류를 처리하고 정상 응답을 돌려준 경우입니다. 상태만 보고 "정상"으로 넘기지 말고 이 값을 함께 보는 것이 좋습니다.

### 2.2 단계 로그와 ModelStepId: 어느 플로우 단계에서 실패했는가

Logs 탭의 시각화 화면이나 **Open Text View**에서 단계별 로그를 봅니다. 텍스트 뷰의 각 단계에는 Branch, ModelStepId, StepId가 붙습니다. `ModelStepId`는 iFlow 모델의 모델링된 단계와 MPL 항목을 연결하고, `StepId`는 Camel 런타임이 부여한 ID입니다. 다시 말해 **디자이너에서 보는 스텝과 로그의 스텝이 1:1이 아닐 수 있으므로**, `ModelStepId`로 같은 스텝에 속한 여러 처리 단계를 묶어서 읽어야 합니다. Split이나 Multicast가 있으면 같은 서브 메시지에 속한 단계가 하나의 Branch로 묶여 표시됩니다.

로그 레벨이 `Debug`나 `Trace`이면 페이로드의 헤더와 내용도 보이고, 오른쪽 위 Download 버튼으로 헤더 파일과 페이로드 파일이 든 zip을 받을 수 있습니다. 재시도가 실행된 메시지는 Logs 탭에 재시도 실행 목록이 최대 50회까지 표시됩니다. 재시도 횟수를 세어 "몇 번 실패했는지"를 판단할 수 있는 것은 이 목록이 있어서입니다.

### 2.3 Exception Subprocess가 잡아도 MPL은 오류로 남습니다

Exception Subprocess는 Integration Process 안에서 발생한 예외를 잡아 별도 흐름으로 처리하는 요소입니다. Error Start 이벤트로 시작해 End Message, Error End, Escalation 이벤트 중 하나로 끝납니다. End Message로 끝내면 예외를 결함 메시지로 감싸 송신측에 응답 본문으로 돌려주고, Error End로 끝내면 예외를 기본 예외 처리기로 다시 던집니다.

여기서 자주 오해하는 점이 있습니다. **예외를 Exception Subprocess가 잡아서 후속 처리를 하더라도 MPL은 오류 상태로 남습니다.** 문서는 "The message processing log will be in an error state even if a user catches an exception and performs additional processing on it"이라고 명시합니다. 그래서 Exception Subprocess 안에서 알림 메일을 보내거나 오류 응답을 만들었더라도 모니터링에는 실패나 에스컬레이션이 보일 수 있고, 반대로 예외가 잡혀 `COMPLETED`로 보이면서도 `LastError`가 채워진 메시지도 있습니다. 어느 쪽이든 상태 하나만으로 판단하지 말아야 합니다.

Exception Subprocess를 설계할 때 지켜야 할 제약도 확인해야 합니다.

- Exception Subprocess 안에는 다른 Exception Subprocess, Integration Process, Local Integration Process, Sender, Receiver, Start Message, Terminate Message, Timer Start, Router, Aggregator, Splitter 등을 둘 수 없습니다.
- 예외 상세는 `${exception.message}`와 `${exception.stacktrace}`로 읽습니다.
- 로컬 통합 프로세스에서 발생한 예외는 메인 통합 프로세스의 Exception Subprocess가 잡지 못합니다.
- **Data Store Write가 중복 키 예외로 실패하는 것은 Exception Subprocess로 잡을 수 없습니다.** 이유는 데이터베이스 트랜잭션이 롤백되기 때문입니다. 중복 방지용 Data Store Write를 예외 처리로 우회하려는 설계는 동작하지 않습니다.
- 오류가 Exception Subprocess에 잡히면 그 시점에서 처리가 종료됩니다. 예외를 잡은 뒤 계속 정상 흐름으로 돌아가는 구조가 아닙니다.

### 2.4 Escalation: 재시도 없이 사람이 판단하도록 상태를 남깁니다

Escalation End Event는 예외를 발생시키는 대신 `ESCALATED` 이벤트를 남깁니다. Escalation Category에는 Routing condition not met, Receiver not reachable, Receiver not found, Not authenticated to invoke receiver, Not authorized to invoke receiver, Receiver tries to redirect, Internal server error in receiver, Others가 있습니다. 즉 수신처에 닿지 못한 이유를 분류해 모니터링과 알림에 남기는 용도입니다.

동작 차이를 정리하면 다음과 같습니다.

| 위치와 교환 패턴 | 결과 |
|---|---|
| 메인 통합 프로세스의 Escalation End Event | `ESCALATED` 이벤트를 던지고 처리 중단 |
| 로컬 통합 프로세스의 Escalation End Event | 이벤트를 던지지만 호출한 메인 흐름은 계속 처리되고 메인 메시지는 `COMPLETED`가 될 수 있음 |
| 동기 교환에서 Escalation | 예외를 발생시키고 메시지는 `ESCALATED`, 송신측은 유효한 응답을 기다림 |
| 비동기 교환에서 Escalation | 예외 없이 메시지 상태가 `ESCALATED` |
| Exception Subprocess 안의 Escalation End Event | 메인이든 로컬이든 처리 중단, 상태는 `ESCALATED` |

`ESCALATED`는 재시도가 걸리지 않은 상태이므로, 운영자가 큐나 원천 시스템에서 직접 재처리 여부를 결정해야 합니다. 자동 재시도를 원하지 않는 비즈니스 오류(검증 실패, 권한 오류, 마스터 데이터 누락)에 Escalation을 쓰고, 일시적 장애에는 JMS 큐 재시도를 붙이는 식으로 나누는 것이 일반적입니다.

### 2.5 흔한 오해 다섯 가지

> MPL의 상태는 "처리 결과"가 아니라 "처리와 재시도의 현재 위치"입니다. `COMPLETED`도 안전을 보장하지 않고, `RETRY`도 실패를 확정하지 않습니다.

- **재시도가 성공했는데도 실패로 보이는 경우**: 로그 레벨이 `Error`이면 재시도 시나리오의 최종 성공이 기록되지 않아 상태가 `RETRY`나 `FAILED`로 남습니다.
- **상태가 `COMPLETED`인데 실제로는 재시도가 더 일어나는 경우**: Non-Exclusive JMS 큐에서는 세션의 커밋/롤백 단계에서 오류가 나면 MPL에는 `COMPLETED`로 보이는데도 재시도가 일어날 수 있습니다. 문서는 MPL이 JMS 재시도의 모든 세부를 반영하지 못하는 경우가 있다고 설명합니다.
- **상태가 `RETRY`인데 큐에 메시지가 없는 경우**: 외부 브로커가 메시지를 전달한 뒤 제거하면 다시 전달하지 않으므로 MPL이 `RETRY`에 머뭅니다.
- **`COMPLETED`인데 오류가 있었다는 기록이 있는 경우**: Exception Subprocess가 오류를 잡아 후속 처리한 메시지는 LastError가 채워질 수 있습니다.
- **`ABANDONED`를 최종 실패로 보는 경우**: 재배포나 노드 종료 중단은 재시도로 재개될 수 있어 최종 상태가 아닙니다.

---

## 3. 첨부, 헤더, 프로퍼티: 오류를 재현할 재료 남기기

### 3.1 Content Modifier와 표준 헤더

MPL에서 검색과 분류에 쓸 수 있는 값은 대부분 iFlow에서 직접 심어야 합니다. Content Modifier나 Script로 설정하는 대표 헤더와 프로퍼티는 다음과 같습니다.

| 이름 | 종류 | 역할과 한도 |
|---|---|---|
| `SAP_Sender` | 헤더 | 송신처 이름을 모니터링에 표시. 처리 중 값을 바꾸면 쉼표로 이어 붙음 |
| `SAP_Receiver` | 헤더 | 수신처 이름을 모니터링에 표시. 덮어쓰려면 프로퍼티 `SAP_ReceiverOverwrite` 사용 |
| `SAP_ApplicationID` | 헤더 | Application Message ID로 검색 가능, 앞 120자만 표시 |
| `SAP_MessageType` | 헤더 | Application Message Type으로 표시, 앞 100자만 표시 |
| `SAP_MessageProcessingLogID` | 헤더/프로퍼티 | 현재 MPL의 ID를 읽기 전용으로 제공 |
| `SAP_MessageProcessingLogCustomStatus` | 프로퍼티 | Custom Status, 영숫자 40자 이내 |
| `SAP_MPL_LogLevel_Internal` 등 | 프로퍼티 | 현재 적용된 로그 레벨을 읽기 전용으로 제공 |
| `SAPJMSRetries` | 헤더 | JMS Non-Exclusive 큐에서 재시도 횟수, JMS sender adapter가 설정 |
| `CamelDuplicateMessage` | 프로퍼티 | Idempotent Process Call에서 중복으로 판정된 경우 `true` |

Multicast처럼 여러 수신처로 보내는 흐름에서는 `SAP_ReceiverOverwrite`를 `true`로 두지 않으면 수신처 이름이 쉼표로 이어 붙어 MPL의 Receiver 필드가 길어집니다. 검색과 집계를 위해 Receiver를 하나로 유지하고 싶다면 이 프로퍼티를 의식적으로 설정해야 합니다.

### 3.2 Script로 첨부와 Custom Header Properties 남기기

Script 스텝에서는 `messageLogFactory.getMessageLog(message)`로 `MessageLog`를 얻어 MPL에 값을 추가합니다. 주요 메서드는 다음과 같습니다.

- `addAttachmentAsString(name, text, mediaType)`: MPL 첨부를 만듭니다. `mediaType`이 `null`이면 `text/plain`으로 간주합니다.
- `addCustomHeaderProperty(name, value)`: MPL에 사용자 정의 이름/값 쌍을 저장합니다. Monitor의 Custom Header Properties 탭에 보이고, 모니터링 화면과 OData API 양쪽에서 검색 조건으로 쓸 수 있습니다.
- `setStringProperty`, `setIntegerProperty`, `setLongProperty`, `setBooleanProperty`, `setFloatProperty`, `setDoubleProperty`, `setDateProperty`: MPL 프로퍼티를 설정합니다. 단, 이 프로퍼티들은 로그 레벨이 `Debug`나 `Trace`일 때만 MPL에 보입니다.

다음 예시는 요청 본문에서 주문번호와 사업파트너를 꺼내 Custom Header Property로 남기고, 외부화 파라미터가 참일 때만 본문의 앞부분을 첨부로 저장하는 형태입니다.

```groovy
import com.sap.gateway.ip.core.customdev.util.Message
import com.sap.it.api.msglog.MessageLog

def Message processData(Message message) {
    def messageLog = messageLogFactory.getMessageLog(message)
    if (messageLog == null) {
        return message
    }

    def orderId = message.getHeaders().get("orderId")
    def partner = message.getHeaders().get("partner")
    messageLog.addCustomHeaderProperty("orderId", orderId)
    messageLog.addCustomHeaderProperty("partner", partner)

    // 긴 문서는 프로퍼티가 아니라 첨부로 남깁니다.
    def body = message.getBody(java.lang.String)
    if (body != null && body.length() > 4000) {
        body = body.substring(0, 4000)
    }
    messageLog.addAttachmentAsString("RequestPayload", body, "text/plain")
    return message
}
```

문서는 **짧은 값은 `setStringProperty`나 Custom Header Property에, 길고 구조가 있는 문서는 `addAttachmentAsString`에** 넣으라고 안내합니다. 또 setStringProperty로 넣은 프로퍼티는 MPL에 알파벳 순으로 정렬되어 표시되므로 스크립트에서 설정한 순서와 다를 수 있습니다.

### 3.3 첨부는 저장공간과 한도를 먼저 계산합니다

MPL 첨부는 편리하지만 테넌트 저장공간을 공유합니다. 문서에 명시된 한도는 다음과 같습니다.

- 작성할 수 있는 MPL 첨부는 **24시간당 1 GB**입니다. 이 한도에 도달하면 한도 아래로 내려갈 때까지 새 첨부가 저장되지 않습니다. Cloud Foundry 환경에서는 SAP BTP 오브젝트 스토어에 저장되고, 한도를 늘리려면 SAP Note 3380591을 참고해야 합니다.
- 한도에 도달하면 회로 차단기가 열려 첨부 저장이 멈추고, 문서는 "MPL Attachment is not writing because Circuit Breaker is open" 같은 상황을 경고합니다.
- Data Store와 Persist 스텝이 쓰는 메시지 저장소, 데이터베이스는 테넌트 전체에서 **32 GB**를 공유합니다. Persist 스텝으로 저장한 메시지는 암호화되어 보관되고 **30일** 뒤 자동 삭제됩니다.
- 모니터링 데이터의 기본 보존 기간도 **30일**입니다. 그보다 오래 보관하려면 아카이빙을 설정해야 합니다.

그래서 운영 환경에서는 페이로드 전체를 매 메시지마다 첨부로 남기지 말고, 오류 분석에 필요한 부분만 남기거나 외부화 파라미터로 첨부를 켜고 끄는 구조가 안전합니다. 문서는 원인 분석 단계에서는 첨부를 여러 개 심는 대신 Trace 기능을 쓰고, 특히 메시지량이 많고 persist 스텝이 많은 iFlow에서는 첨부가 디스크 한도를 밀어 올릴 수 있다고 경고합니다. 첨부의 미리보기는 텍스트, XML, CSV, TSV, HTML 형식을 지원하며 XML과 HTML은 태그가 포함된 텍스트로 표시됩니다.

### 3.4 오래된 로그는 아카이빙으로 넘깁니다

30일이 지나 사라지는 MPL을 장기 보관해야 할 때는 Data Archiving 기능을 씁니다. Cloud Foundry 환경에서만 제공되고, 서비스 플랜에 따라 가용성이 달라집니다. CMIS 1.1을 지원하는 외부 CMS(Content Management System) 목적지가 필요하고, 아카이빙 대상 iFlow마다 Sender Channel Messages, Receiver Channel Messages, Persisted Messages, Log Attachments 중 무엇을 보관할지 설정합니다.

보관 조건은 세 가지입니다. 아카이빙 설정이 켜진 iFlow가 만든 MPL이어야 하고, MPL의 종료 시각 기준으로 설정한 일수(기본 7일)가 지나야 하며, 상태가 `DISCARDED`가 아니어야 합니다. `DISCARDED`를 제외한 나머지 상태는 조건을 채우면 아카이빙됩니다. 보관되는 MPL의 sender와 receiver 값은 최대 40자로 잘리며, Persist 스텝이 암호화한 데이터도 CMS에 보관될 때는 암호화되지 않습니다. 페이로드 녹화는 AS2, ELSTER, OData, HTTPS, MAIL, HTTP, RFC, SFTP, SuccessFactors, SOAP, XI, IDoc 어댑터에서 지원됩니다.

---

## 4. 재처리: 누가, 무엇을, 몇 번 다시 시도하는가

### 4.1 재시도 주체를 먼저 구분합니다

오류가 났을 때 메시지를 다시 보내는 주체는 하나가 아닙니다. 송신 애플리케이션이 재시도하는 경우(Sender Handles Retry), SAP CPI가 재시도하는 경우, 수신처 어댑터가 자체적으로 재시도하는 경우(SFTP 어댑터 등)가 있습니다. SAP CPI가 재시도를 맡는 대표 수단은 **JMS 큐를 쓰는 JMS 어댑터**와 **XI sender 어댑터**, 그리고 Data Store를 쓰는 패턴입니다. 즉 설계에 따라 "누가 재시도할지"를 먼저 정해야 하고, 송신측과 CPI가 동시에 재시도하면 같은 메시지가 여러 번 처리될 수 있습니다.

동기 HTTP 인바운드 iFlow는 재시도 동안에도 처리 자원을 계속 점유합니다. 수신 어댑터가 재시도하는 동안 동기 iFlow 인스턴스가 응답을 기다리느라 워커 자원을 잡고 있으면, 다른 메시지 처리에 쓸 자원이 줄어듭니다. 문서는 Cloud Integration 런타임에서 자원 고갈이 헬스 체크를 막아 런타임 자동 재시작을 유발할 수 있고, Edge Integration Cell에서는 용량이 바닥나면 HTTP 503을 반환한다고 설명합니다. 테넌트 재시작으로 `ABANDONED`가 된 iFlow를 관리자가 모니터링해야 하는 이유입니다. 동기 연동에는 멱등성(idempotency)을 함께 설계하지 않으면, 재시도가 같은 영업 작업을 여러 번 호출할 수 있습니다.

### 4.2 JMS 큐 재시도 설정: Exclusive와 Non-Exclusive를 섞으면 안 됩니다

JMS 수신 어댑터는 메시지를 큐에 넣고, JMS 송신 어댑터가 그 큐에서 메시지를 꺼내 처리합니다. 오류가 나면 송신 어댑터의 설정에 따라 재시도합니다. 핵심 설정은 다음과 같습니다.

| 설정 | Exclusive 큐 | Non-Exclusive 큐 |
|---|---|---|
| Access Type | 한 번에 소비자 하나, 순서 보장, 오류가 나면 뒤 메시지도 막힘 | 여러 워커가 병렬 소비, 순서 보장 없음 |
| Retry Interval | 1~60분 | 1~10,080분 |
| Exponential Backoff | 재시도 간격을 매번 2배로 | 재시도 간격을 매번 2배로 |
| Maximum Retry Interval | 10~180분, 기본 60분 | 10~43,200분, 기본 60분 |
| Dead-Letter Queue | 사용 불가 | 사용 가능(기본 켜짐) |
| Number of Concurrent Processes | 해당 없음 | 워커당 값, 기본 1, 보통 1~5 권장 |

JMS 송신 어댑터는 재시도 간격은 정할 수 있지만 **"몇 번 재시도한 뒤 종료"라는 횟수는 설정할 수 없습니다.** Non-Exclusive 큐에서 횟수 제한이 필요하면 Exception Subprocess에서 JMS 송신 어댑터가 설정한 헤더 `SAPJMSRetries`를 읽어 처리하는 방식으로 직접 구현해야 합니다.

Dead-Letter Queue는 메시지가 워커 노드의 메모리 부족(OOM)을 일으켜 처리가 중단되고, JMS 송신 어댑터가 두 번 더 재시도했는데 매번 다시 노드가 OOM으로 죽은 경우에 메시지를 처리 대상에서 빼고 큐에서 `Blocked`로 표시하는 기능입니다. 이때 잠금 항목이 생기고 **Message Locks**에서 이를 보고 Release로 다시 재시도를 시작할 수 있습니다. Dead-Letter Queue는 Non-Exclusive에서만 제공되고 기본으로 켜져 있습니다. 대용량 메시지가 반복적으로 노드를 죽이는 상황을 막아 주지만, 잠금을 푸는 것이 곧 재시도라는 점을 알고 눌러야 합니다.

Access Type은 큐를 만든 뒤에는 바꿀 수 없습니다. 바꾸려면 iFlow를 undeploy하고 큐를 삭제한 뒤 새 Access Type으로 다시 배포해야 합니다. 같은 큐를 쓰는 JMS 송신 어댑터와 수신 어댑터의 Access Type이 서로 같아야 한다는 점도 확인해야 합니다. 수신 어댑터의 Retention Threshold for Alerting은 기본 2일, Expiration Period는 기본 30일이고 최대 180일입니다. Expiration Period는 Retention Threshold보다 작지 않게, 권장은 최소 두 배로 잡습니다.

### 4.3 JMS 큐에서 실제로 무슨 일이 일어나는가

JMS 큐 내부에는 Processing Queue, Error Queue(Non-Exclusive만), Chunking Queue가 있습니다. 5 MB를 넘는 메시지는 5 MB짜리 부모 메시지와 여러 청크로 나뉘어 저장됩니다. 오류가 난 메시지는 즉시 버려지지 않고 Error Queue에 머물렀다가, 설정한 재시도 간격이 지나면 Processing Queue로 되돌아갑니다. Cloud Integration에는 **1분마다 도는 재시도 작업**이 있어 비어 있지 않은 Error Queue를 순서대로 훑으며 메시지를 Processing Queue 끝으로 옮깁니다. 큐 하나를 다 보고 다음 큐로 넘어갈 때는 5초의 타임아웃이 있습니다. 큐가 많으면 이 순회 주기 때문에 실제 재시도 시각이 설정값과 조금씩 어긋날 수 있습니다.

Queue Monitor의 Messages 화면에서는 메시지별로 상태 Waiting, Overdue, Failed, Blocked와 함께 Retry Count, Next Retry On, Retain Until, Due At을 볼 수 있습니다. Due At은 메시지를 만든 시각에 어댑터의 Retention Threshold for Alerting 일수를 더한 값이고, 이 시각을 넘기면 상태가 Overdue로 바뀝니다. Retain Until이 지나면 메시지는 자동으로 삭제됩니다.

여기서 꼭 알아야 할 함정은 **Non-Exclusive 큐가 Exactly Once를 보장하지 않는다**는 점입니다. 소비자가 메시지를 처리하는 도중 JMS 브로커와의 연결이 끊기면 브로커가 잡고 있던 메시지 잠금이 풀려 다른 소비자가 같은 메시지를 다시 받아 처리할 수 있습니다. 연결이 끊긴 첫 소비자는 그 사실을 모른 채 계속 처리할 수 있어, 두 소비자가 같은 메시지를 병렬로 처리하는 상황이 생깁니다. 브로커가 `JMSRedelivered`를 세워 재전달하는 경우에는 별도의 Error Queue로 옮기고 그 이동에 대해 별도의 MPL이 남습니다. SAP 문서는 이 경우들 때문에 MPL이 재시도 과정을 모두 반영하지 못할 수 있고, 재시도 시각이 설정과 달라질 수 있으며, 오류가 보이지 않는데도 재시도가 일어날 수 있다고 적어 두었습니다. JMS 프로세스가 Exactly Once를 전제로 동작하는데 이 전제가 깨지면, 시스템이 워커 노드 장애로 간주해 18분 간격의 플랫폼 재시도를 적용할 수도 있습니다.

Exclusive 큐는 재시도를 JMS 브로커가 관리하고 Non-Exclusive처럼 별도 Error Queue를 쓰지 않습니다. 순서 보장이 필요한 연동에만 쓰고, 처리량이 필요한 연동은 Non-Exclusive로 두되 수신처 멱등성을 함께 설계하는 편이 현실적입니다.

### 4.4 Data Store로 재처리하기: 큐보다 통제가 필요할 때

JMS 큐 대신 Data Store에 실패 메시지를 저장하고 다시 꺼내 처리할 수도 있습니다. Data Store Operations 스텝에는 Write, Get, Select, Delete 네 가지가 있습니다. Write로 저장하고, Get으로 특정 Entry ID 하나를, Select로 조건에 맞는 여러 건을 한 번에 꺼내며, Delete로 Entry ID 하나를 지웁니다. Data Store는 Delete 스텝으로 통째로 지울 수 없고 항목 단위로만 지울 수 있습니다. Name은 40자, Entry ID는 255자 제한이고, Visibility는 Global과 Integration Flow(로컬)로 나뉩니다. Get과 Select는 입력 메시지의 본문을 덮어쓰므로 본문이 필요하면 Content Modifier나 다른 스텝으로 먼저 보관해야 합니다. Select의 폴링 건수 기본값은 1이고, 헤더 `SapDataStoreMaxResults`가 있으면 그 값이 우선합니다. 컴포넌트 버전 1.5부터 Get 결과에 `SAP_DataStoreCreatedAt`과 `SAP_DataStoreExpiresAt` 헤더가 붙습니다.

재처리를 자동화하는 방식은 두 가지입니다. Timer로 도는 iFlow가 Select로 꺼내 다시 보내고 성공하면 Delete하는 루프, 또는 **Data Store sender adapter**가 Data Store를 주기적으로 폴링해 iFlow를 실행하는 방식입니다. Data Store sender adapter의 Poll Interval은 1~300초(기본 10초), Retry Interval은 1~1,440분(기본 1분), Exponential Backoff는 기본 꺼짐, Maximum Retry Interval은 기본 60분(최소 10분, 최대 1,440분)입니다. Poll Interval을 1초처럼 작게 잡으면 Data Store에 부하가 커지므로 주의해야 합니다.

Data Store와 JMS 큐의 선택 기준은 문서가 표로 정리하고 있습니다.

| 질문 | Data Store | JMS 큐 |
|---|---|---|
| iFlow 처리 중에 데이터를 꺼낼 수 있는가 | 가능 | 불가 |
| 데이터가 iFlow 실행을 시작할 수 있는가 | 가능(Data Store sender adapter) | 가능(브로커가 push) |
| 여러 건을 병렬 소비할 수 있는가 | 병렬 인입은 가능, 스케줄러 iFlow는 불가 | 가능(Non-Exclusive) |
| 같은 데이터를 여러 번 꺼낼 수 있는가 | 만료되거나 지우기 전까지 가능 | 성공 처리되면 사라짐 |
| 대용량 메시지 처리에 적합한가 | 권장하지 않음 | 적합 |

정리하면, **재처리와 중복 방지의 정확한 통제가 중요하고 메시지량이 크지 않으면 Data Store**, **처리량이 크고 순서·병렬 소비를 다뤄야 하면 JMS 큐**가 맞습니다. 어느 쪽이든 Data Store와 JMS를 한 트랜잭션으로 묶을 수 없다는 점(문서의 Transaction Handling Guidelines)을 기억해야 합니다. Data Store Write는 성공했는데 이어지는 수신 호출이 실패하면, 재시도 때 Data Store 쓰기가 다시 실행되어 카운터가 두 번 올라가는 식의 부작용이 생깁니다. 이것을 막는 것이 다음 절의 Idempotent Process Call입니다.

### 4.5 Idempotent Process Call: 재시도가 중복 결제를 만들지 않게

Idempotent Process Call은 메시지 ID가 이미 성공적으로 처리됐는지 확인하고, 중복이면 호출한 로컬 통합 프로세스를 건너뛰거나 중복으로 표시하는 스텝입니다. 보통 메시지 ID로 `${header.SAP_MessageProcessingLogID}`를 쓰고, Skip Process Call for Duplicates를 선택해 두면 두 번째 실행부터 로컬 프로세스가 실행되지 않습니다. Skip을 해제하면 항상 실행하되 프로퍼티 `CamelDuplicateMessage`가 `true`인지로 중복 여부를 판단할 수 있습니다.

동작에서 중요한 점은 다음과 같습니다.

- 로컬 프로세스가 **완전히 성공해야만** 그 메시지가 처리 완료로 기록됩니다. 중간에 오류가 나면 다음 재시도에서 오류가 난 스텝 앞까지 다시 실행됩니다.
- 저장된 메시지 ID는 기본적으로 **90일** 뒤 삭제됩니다. 그 이후에는 같은 ID가 와도 중복으로 탐지하지 못합니다.
- 중복 판정은 **그 스텝 인스턴스에만** 묶입니다. 다른 스텝이나 재모델링한 스텝은 같은 메시지 ID를 공유하지 않습니다.
- Idempotent Process Call은 Exactly Once의 두 번째 수단입니다. 수신처 자체가 멱등하지 않으면 호출 타임아웃이나 수신처의 응답 유실 상황에서 중복을 완전히 막을 수 없습니다. 결국 **수신처가 멱등해야 Exact Once가 성립**합니다.

멱등성은 재시도 설계 전반에도 해당합니다. 이 블로그의 [재시도 폭주와 서킷 브레이커](https://find-marshmello.tistory.com/321) 글에서 다룬 backoff와 jitter, 재시도 예산 개념은 SAP CPI 밖의 애플리케이션에도 그대로 적용되고, [멱등성 키 API](https://find-marshmello.tistory.com/300) 글의 선점·완료 기록 패턴은 수신측 API를 설계할 때 참고할 수 있습니다.

### 4.6 수동 재처리: Queue Monitor에서 무엇을 누를 수 있는가

Monitor의 **Manage Stores > Message Queues** 화면에서 큐와 메시지를 직접 다룰 수 있습니다. 큐 단위 동작과 메시지 단위 동작이 다릅니다.

| 대상 | 동작 | 제약과 권한 |
|---|---|---|
| 큐 | Retry | Non-Exclusive 큐만 가능, 멈춘 큐는 재시도 불가 |
| 큐 | Usage | Processing, Error, Chunking 하위 큐 사용량 확인, Stop/Start, Configure Size |
| 큐 | Where-Used | 해당 큐를 쓰는 iFlow 확인 |
| 큐 | Move | 원본 큐의 메시지를 다른 큐로 이동, 이동 중 유입된 일부만 처리하고 멈출 수 있음 |
| 메시지 | Retry | Non-Exclusive만 가능, `PI_Integration_Developer` 또는 `PI_Administrator` 필요 |
| 메시지 | Delete | `PI_Administrator` 필요 |
| 메시지 | Move | 최대 100건까지만 이동, Exclusive 큐에서 옮기면 순서 보장 없음 |
| 메시지 | Download | 본문, `headers.prop`, `properties.prop`, attachments 폴더를 zip으로 Download |

수동 재시도 전에 반드시 확인할 것이 있습니다. 이 메시지가 이미 수신처에 도달했을 가능성이 있는지, 수신처가 중복을 견딜 수 있는지, 그리고 다시 보내는 것이 상태 복구인지 아닌지입니다. 상태가 `Blocked`인 메시지는 노드가 여러 번 죽은 원인일 수 있으므로 크기와 iFlow를 먼저 점검합니다. Message Locks에서 잠금을 Release하면 재시도가 다시 시작되지만, 문서는 잠금을 풀기 전에 원인과 잠금의 관계를 충분히 확인하라고 경고합니다. 잘못 풀면 데이터 불일치가 생길 수 있습니다.

### 4.7 상태별 재처리 결정 표

| MPL 상태 | 지금 일어나고 있는 일 | 첫 행동 | 주의사항 |
|---|---|---|---|
| `PROCESSING` | 처리 중 | 처리 시간과 노드 확인, 비정상적으로 길면 워커 점검 | 집계 메시지는 오래 유지될 수 있음 |
| `RETRY` | 자동 재시도 대기 또는 진행 | Queue Monitor의 Retry Count와 Next Retry On 확인, 원인 수정 후 재배포 | 수동 재발송 금지, Error 로그 레벨이면 성공도 RETRY로 남음 |
| `FAILED` | 재시도 불가 최종 실패 | Status의 마지막 오류와 단계 로그 확인, 원인 수정 | 재처리 시 중복 확인 |
| `ESCALATED` | 재시도 없이 오류 종료 | Escalation Category와 예외 메시지 확인 | 동기 메시지는 송신측에 오류 반환 |
| `ABANDONED` | 중단됨, 재개 가능 | 재배포·종료 중단인지 확인, 재시도 설정 확인 | 최종 상태가 아님 |
| `CANCELLED` | JMS 큐 항목 수동 취소 | 취소 사유 확인, 필요하면 원천에서 재전송 | `COMPLETED`가 나중에 덮어쓸 수 있음 |
| `DISCARDED` | Timer 재시작으로 원래 로그 폐기 | 새 Message ID의 처리 결과 확인 | 아카이빙 대상 아님 |
| `COMPLETED` | 전달 성공 | LastError와 IntermediateError 확인 | Exception Subprocess가 오류를 삼킨 경우 있음 |

---

## 5. OData API로 MPL을 자동 점검하기

### 5.1 엔드포인트와 권한

Monitor 화면의 대부분 엔티티는 OData V2 API로도 접근할 수 있습니다. 서비스 루트는 `https://<host address>/api/v1`이고, 리소스 경로는 `MessageProcessingLogs`입니다. API 클라이언트는 Cloud Foundry 환경에서 Inbound HTTP 연결을 설정하고 **OAuth client credentials** 방식으로 토큰을 받는 구성이 권장됩니다. 역할 템플릿은 **MonitoringDataRead**가 필요하고, 첨부를 보려면 **MessagePayloadsRead**가 추가로 필요합니다. ID Mapper를 쓰려면 `MessageProcessingLocksRead`가 필요합니다. POST, PUT, DELETE처럼 상태를 바꾸는 요청을 보내려면 먼저 `X-CSRF-Token: Fetch` 헤더로 GET을 보내 토큰을 받아야 합니다.

API 문서와 예시는 SAP Business Accelerator Hub의 Message Processing Logs 페이지에 있습니다. 엔티티는 Logs(메인), Adapter Attributes, Attachments, Custom Header Properties, Error Information, ID Mapper, Idempotent Repository(더 이상 사용하지 않음), External Logging, Data Archiving으로 구성됩니다.

### 5.2 MessageProcessingLogs 필터 조회

시간 범위와 상태, iFlow 이름으로 MPL 목록을 가져오는 기본 형태는 다음과 같습니다.

```bash
curl -s -G "https://<tenant-host>/api/v1/MessageProcessingLogs" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" \
  --data-urlencode "\$inlinecount=allpages" \
  --data-urlencode "\$filter=Status eq 'FAILED' and LogStart gt datetime'2027-01-02T00:00:00' and LogStart lt datetime'2027-01-02T06:00:00'" \
  --data-urlencode "\$orderby=LogStart desc" \
  --data-urlencode "\$top=50" \
  --data-urlencode "\$select=MessageGuid,CorrelationId,ApplicationMessageId,IntegrationFlowName,Status,CustomStatus,LogLevel,LogStart,LogEnd,Sender,Receiver"
```

주요 필드는 다음과 같습니다.

| 필드 | 설명 |
|---|---|
| `MessageGuid` | 메시지의 고유 ID, 다른 리소스를 호출할 때의 키 |
| `CorrelationId` | 함께 처리되는 메시지를 묶는 ID |
| `ApplicationMessageId` / `ApplicationMessageType` | 헤더로 심은 업무 ID와 메시지 유형 |
| `IntegrationFlowName` | 처리한 iFlow 이름 |
| `IntegrationArtifact` | 아티팩트의 Id, Name, Type, Package 정보 |
| `Status` | COMPLETED, PROCESSING, RETRY, ESCALATED, FAILED, CANCELLED, DISCARDED, ABANDONED |
| `CustomStatus` | 헤더/프로퍼티로 심은 사용자 정의 상태 |
| `LogLevel` | 기록된 로그 레벨 |
| `LogStart` / `LogEnd` | 처리 시작과 종료 시각 |
| `Sender` / `Receiver` | 모니터링에 표시되는 송신처와 수신처 |
| `AlternateWebLink` | Monitor 화면으로 이동하는 링크 |
| `TransactionId` / `PredecessorMessageGuid` | 트랜잭션 ID와 앞선 메시지 ID |

필터를 쓸 때는 시간 조건을 반드시 좁게 잡습니다. 문서에는 특정 조회가 부하를 유발한다고 판단될 때 SAP가 400 Bad Request로 요청을 막는 경우(KBA 3291354)가 소개되어 있고, 목록 조회는 한 번에 50건씩 페이지를 넘기는 구조입니다. `$inlinecount=allpages`는 전체 건수를 함께 요구하므로 넓은 기간에 걸면 부담이 커집니다. 운영 점검용으로는 최근 1시간처럼 짧은 구간을 주기적으로 조회하는 편이 안전합니다.

### 5.3 ErrorInformation, Attachments, CustomHeaderProperties

오류 문장은 `MessageProcessingLogs('{MessageGuid}')`의 하위 항목으로 노출되지만, **탐색 속성(navigation property)이 지연 로딩 형태**라서 목록 응답에는 URI만 들어 있습니다. `$expand=ErrorInformation`이나 `$expand=CustomHeaderProperties`를 붙이면 OData 어댑터나 API에서 **501 Not Implemented**가 나오는 사례가 SAP KBA 3323838과 SAP Community에 보고되어 있습니다. `$select=LastError`도 목록 API에서 필드가 노출되지 않는 사례가 보고되었습니다.

현실적인 방법은 메시지별로 하위 리소스를 개별 호출하는 것입니다.

```bash
# 오류 정보(평문 텍스트)
curl -s "https://<tenant-host>/api/v1/MessageProcessingLogErrorInformations('<MessageGuid>')/\$value" \
  -H "Authorization: Bearer $TOKEN"

# 첨부 목록과 첨부 내용
curl -s "https://<tenant-host>/api/v1/MessageProcessingLogs('<MessageGuid>')/Attachments" \
  -H "Authorization: Bearer $TOKEN"

# 사용자 정의 헤더 프로퍼티
curl -s "https://<tenant-host>/api/v1/MessageProcessingLogs('<MessageGuid>')/CustomHeaderProperties" \
  -H "Authorization: Bearer $TOKEN"
```

CustomHeaderProperties에 `$orderby`를 쓰려면 `Name,Value` 또는 `Name desc,Value desc` 조합만 지원됩니다. 그 밖의 정렬이 필요하면 클라이언트에서 정렬해야 합니다. 상태가 `DISCARDED`인 메시지는 오류 정보를 갖지 않기 때문에, `DISCARDED` 메시지에 대해 오류 정보를 빈번히 조회하면 시스템에 불필요한 부하가 걸립니다. 첨부 조회에는 앞서 말한 `MessagePayloadsRead` 권한이 필요합니다.

목록 응답 항목은 대략 다음 형태입니다. 아래 JSON은 설명용으로 필드 이름만 맞춘 예시이며 실제 값은 테넌트마다 다릅니다.

```json
{
  "d": {
    "results": [
      {
        "MessageGuid": "005056ab-1234-1edc-abcd-1234567890ab",
        "CorrelationId": "0f4a2d1c2b7e4f6a90d1b2c3d4e5f601",
        "ApplicationMessageId": "PO-20270102-000123",
        "ApplicationMessageType": "ZPO_CREATE",
        "IntegrationFlowName": "S4_Order_To_WMS",
        "Status": "RETRY",
        "CustomStatus": "WMS_TIMEOUT",
        "LogLevel": "INFO",
        "LogStart": "/Date(1798845300000)/",
        "LogEnd": "/Date(1798845342000)/",
        "Sender": "S4_HANA",
        "Receiver": "WMS",
        "ErrorInformation": {
          "__deferred": {
            "uri": "https://<tenant-host>/api/v1/MessageProcessingLogErrorInformations('005056ab-1234-1edc-abcd-1234567890ab')"
          }
        }
      }
    ]
  }
}
```

### 5.4 점검 스크립트 예시

아래는 최근 1시간 사이의 FAILED와 ESCALATED 메시지를 조회해 한 줄씩 출력하고, 실패 건은 오류 텍스트를 붙여 보는 bash 예시입니다. `jq`, OAuth 토큰 획득, 시간 문자열 생성이 먼저 준비되어 있어야 합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST="${CPI_HOST:?테넌트 호스트}"
TOKEN="${CPI_TOKEN:?OAuth access token}"
FROM="2027-01-02T00:00:00"
TO="2027-01-02T01:00:00"

curl -s -G "https://${HOST}/api/v1/MessageProcessingLogs" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Accept: application/json" \
  --data-urlencode "\$filter=(Status eq 'FAILED' or Status eq 'ESCALATED') and LogStart gt datetime'${FROM}' and LogStart lt datetime'${TO}'" \
  --data-urlencode "\$orderby=LogStart desc" \
  --data-urlencode "\$top=50" \
  --data-urlencode "\$select=MessageGuid,IntegrationFlowName,Status,LogStart,Sender,Receiver" \
| jq -r '.d.results[] | [.MessageGuid, .IntegrationFlowName, .Status, .LogStart, .Sender, .Receiver] | @tsv' \
| while IFS=$'\t' read -r guid iflow status start sender receiver; do
    echo "== ${status} | ${iflow} | ${guid} | ${start}"
    curl -s "https://${HOST}/api/v1/MessageProcessingLogErrorInformations('${guid}')/\$value" \
      -H "Authorization: Bearer ${TOKEN}" | head -c 500
    echo
  done
```

이 스크립트는 수십 건의 실패 메시지를 사람이 훑는 용도입니다. 실패 메시지가 수천 건씩 나는 환경에서 메시지마다 오류 정보를 호출하면 부하와 시간이 함께 늘어나므로, 그런 환경은 External Logging으로 로그를 외부 SIEM이나 로그 저장소로 보내거나 Data Archiving으로 장기 보관하는 설계를 검토해야 합니다.

### 5.5 API 조회 시 주의사항

- API는 모니터링 UI와 같은 데이터를 보므로, 대시보드가 자주 폴링하면 그만큼 테넌트에 부하가 갑니다. 폴링 주기와 시간 범위를 제한합니다.
- 필터는 목록을 좁히는 데만 쓰고, 하위 엔티티는 개별 호출로 가져옵니다. `$expand`는 현재 지원되지 않는 조합이 있습니다.
- `$top`과 페이지 넘김으로 끊어 읽고, 전체 건수는 필요한 경우에만 `$inlinecount=allpages`로 요청합니다.
- `DISCARDED` 메시지에는 오류 정보가 없으므로 조회 대상에서 빼는 것이 좋습니다.
- 토큰은 `MonitoringDataRead` 최소 권한으로 발급하고, 첨부가 필요할 때만 `MessagePayloadsRead`를 더합니다.

---

## 6. 장애 대응 체크리스트와 흔한 함정

### 6.1 단계별 체크리스트

1. Monitor Message Processing에서 시간 범위를 incident 시간대 좁게 잡고 iFlow와 상태로 필터합니다.
2. Status 탭의 마지막 오류와 Properties 탭의 Message ID, Correlation ID, Predecessor ID, Application Message ID를 기록합니다.
3. Correlation ID로 같은 시나리오의 앞뒤 MPL과 연결된 iFlow(ProcessDirect, JMS, 로컬 호출)를 함께 찾습니다.
4. 상태가 `RETRY`면 수동 재발송을 멈추고 Queue Monitor에서 Retry Count, Next Retry On, Retain Until, Due At을 확인합니다.
5. 상태가 `FAILED`나 `ESCALATED`면 Logs 탭에서 실패한 ModelStepId와 예외 메시지를 확인하고, Exception Subprocess가 잡았는지 Escalation으로 끝났는지 구분합니다.
6. 로그 레벨이 `Error`가 아닌지 확인합니다. `Error`에서 재시도가 성공하면 상태가 `RETRY`나 `FAILED`로 남을 수 있습니다.
7. 첨부가 없다고 해서 처리 자료가 없는 것은 아닙니다. 로그 레벨, 첨부 1 GB 한도, Error 레벨의 첨부 미기록을 확인합니다.
8. 원인을 수정한 뒤 재처리 경로를 고릅니다. JMS 큐는 재배포만으로 다음 재시도가 돌고, Data Store는 재시도 스텝이나 Data Store sender adapter를 확인합니다.
9. 수동으로 큐 메시지를 Retry하거나 Move하기 전에 수신처의 멱등성과 이미 처리됐을 가능성을 확인합니다. `Blocked` 메시지는 크기와 OOM 여부를 먼저 봅니다.
10. 재처리 후에는 상태가 `COMPLETED`인지, `CustomStatus`와 `LastError`에 무엇이 남았는지, 같은 메시지가 두 번 전달되지 않았는지까지 확인합니다.

### 6.2 자주 겪는 함정

| 함정 | 결과 | 대응 |
|---|---|---|
| 재시도 중인 메시지를 원천에서 다시 전송 | 같은 메시지가 두 번 처리됨 | 상태가 RETRY면 재발송을 멈추고 송신측 재시도 정책 확인 |
| 수신처가 멱등하지 않은데 Non-Exclusive 큐 사용 | 연결 끊김 시 중복 전달 가능 | Idempotent Process Call, 수신처 멱등 키, Exclusive 검토 |
| Error 로그 레벨에서 재시도 시나리오 운영 | 성공한 재시도가 RETRY/FAILED로 보임 | Info 레벨 유지, Error는 성공 로그가 불필요한 곳에만 |
| 페이로드 전체를 매번 MPL 첨부로 저장 | 24시간 1 GB 한도 초과, 첨부 저장 중단 | 필요한 부분만, 외부화 파라미터로 on/off, Trace는 짧게 |
| Trace 레벨을 운영에 계속 켜 둠 | 민감 정보 기록, 자원 소모, 10분 뒤 자동 해제 | 테스트 환경에서만, 끝나면 원복 |
| Exception Subprocess가 잡았으니 성공으로 판단 | MPL은 오류 상태, LastError 존재 | 상태와 LastError를 함께 모니터링 |
| Data Store Write 중복 키 예외를 Exception Subprocess로 처리 | 잡을 수 없음(트랜잭션 롤백) | Idempotent Process Call이나 사전 조회로 설계 |
| Queue Access Type을 배포 후 변경 | 변경 불가 | undeploy, 큐 삭제, 재배포 |
| Message Locks를 무조건 Release | 데이터 불일치 위험 | 원인 확인 후 Release, Blocked 메시지는 크기 점검 |
| OData API로 `$expand=ErrorInformation` 호출 | 501 Not Implemented | 하위 리소스 개별 호출 |
| 30일 지난 MPL을 찾음 | 모니터링 데이터 기본 보존 30일 | Data Archiving 또는 External Logging |

### 6.3 정리

> MPL은 "무슨 일이 있었는지"가 아니라 "지금 어디까지 왔는지"를 보여 줍니다. 상태(RETRY, FAILED, ESCALATED, ABANDONED)와 LastError, 로그 레벨, 큐의 재시도 일정, 수신처의 멱등성을 함께 읽을 때 비로소 안전한 재처리 판단이 됩니다. 자동 점검은 OData API로 최소 시간 범위만 주기적으로 조회하고, 상세 오류는 하위 리소스 개별 호출로 가져오며, 첨부와 Trace는 한도와 민감정보를 계산해 켜야 합니다.

---

## 참고 자료

- SAP Help Portal, Monitor Message Processing: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/monitor-message-processing
- SAP Help Portal, Message Status: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/message-status
- SAP Help Portal, Setting Log Levels: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/setting-log-levels
- SAP Help Portal, Message Processing Log - Text View: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/message-processing-log-text-view
- SAP Help Portal, Using Message Processing Log Attachments: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/using-message-processing-log-attachments
- SAP Help Portal, Add Information to the Message Processing Log: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/add-information-to-the-message-processing-log
- SAP Help Portal, Use Custom Header Properties to Search for Message Processing Logs: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/use-custom-header-properties-to-search-for-message-processing-logs
- SAP Help Portal, Message Processing Logs (OData API): https://help.sap.com/docs/cloud-integration/sap-cloud-integration/message-processing-logs
- SAP Help Portal, Apply the Retry Pattern: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/apply-the-retry-pattern
- SAP Help Portal, Apply the Retry Pattern with JMS Queue: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/apply-the-retry-pattern-with-jms-queue
- SAP Help Portal, Configure the JMS Sender Adapter: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/configure-the-jms-sender-adapter
- SAP Help Portal, Configure the JMS Receiver Adapter: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/configure-the-jms-receiver-adapter
- SAP Help Portal, JMS Adapter: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/jms-adapter
- SAP Help Portal, JMS Resource Limits and Optimizing their Usage: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/jms-resource-limits-and-optimizing-their-usage
- SAP Help Portal, Monitoring Scenarios that Include Message Queues: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/monitoring-scenarios-that-include-message-queues
- SAP Help Portal, Managing Queues: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/managing-queues
- SAP Help Portal, Managing Messages Stored in Queues: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/managing-messages-stored-in-queues
- SAP Help Portal, Message Locks: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/message-locks
- SAP Help Portal, Define Data Store Operations: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/define-data-store-operations
- SAP Help Portal, Data Store Sender Adapter: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/data-store-sender-adapter
- SAP Help Portal, Data Store, Variables, and JMS Queues: When to Use Which Option?: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/data-store-variables-and-jms-queues-when-to-use-which-option
- SAP Help Portal, Define Idempotent Process Call: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/define-idempotent-process-call
- SAP Help Portal, Idempotent Process Call Handles Duplicates (with JMS and Data Store Operations): https://help.sap.com/docs/cloud-integration/sap-cloud-integration/idempotent-process-call-handles-duplicates-with-jms-and-data-store-operations
- SAP Help Portal, Define Exception Subprocess: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/define-exception-subprocess
- SAP Help Portal, Define an Escalation Event: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/define-an-escalation-event
- SAP Help Portal, Escalation End Event Behavior: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/escalation-end-event-behavior
- SAP Help Portal, Persist Messages: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/persist-messages
- SAP Help Portal, Archiving Data, Cloud Foundry Environment: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/archiving-data-cloud-foundry-environment
- SAP Help Portal, Headers and Exchange Properties Provided by the Integration Framework: https://help.sap.com/docs/cloud-integration/sap-cloud-integration/headers-and-exchange-properties-provided-by-the-integration-framework
- SAP Business Accelerator Hub, Message Processing Logs API: https://api.sap.com/api/MessageProcessingLogs/resource
- SAP Business Accelerator Hub, Message Stores API: https://api.sap.com/api/MessageStore/resource
- SAP-docs GitHub, btp-integration-suite (SAP Help Portal 문서 원문 저장소): https://github.com/SAP-docs/btp-integration-suite
- SAP KBA 3291354, Getting Bad Request 400 error when sending OData API request to Message Processing Logs API: https://userapps.support.sap.com/sap/support/knowledge/en/3291354
- SAP KBA 3323838, $expand causes "not implemented" error in iflow execution with OData adapter in SAP Cloud Integration: https://userapps.support.sap.com/sap/support/knowledge/en/3323838
- SAP KBA 3062939, FAQ: The Message Processing Log, Audit Log and System Log in SAP Cloud Integration: https://userapps.support.sap.com/sap/support/knowledge/en/3062939
- SAP Note 3380591 (MPL attachment 오브젝트 스토어 한도 증설): https://me.sap.com/notes/3380591
- SAP Community, Fetching ErrorInformation from CPI Message Processing Logs: https://community.sap.com/t5/technology-blog-posts-by-members/fetching-errorinformation-from-cpi-message-processing-logs/ba-p/14279184
- SAP Community, Troubleshooting Message Processing in the Web Application of SAP Cloud Integration: https://community.sap.com/t5/technology-blog-posts-by-sap/troubleshooting-message-processing-in-the-web-application-of-sap-cloud/ba-p/13356024
- SAP Community, Configure Asynchronous Messaging with Retry Using JMS Adapter: https://blogs.sap.com/2017/06/19/cloud-integration-configure-asynchronous-messaging-with-retry-using-jms-adapter/
- SAP Community, Configure Dead Letter Handling in JMS Adapter: https://blogs.sap.com/2017/07/17/cloud-integration-configure-dead-letter-handling-in-jms-adapter/
- 이 블로그, [ERP 연동] SAP IDoc 오류 상태(51, 53 등)와 재처리: https://find-marshmello.tistory.com/318
- 이 블로그, [ERP 연동] SAP OData와 REST API 연동 패턴: https://find-marshmello.tistory.com/309
- 이 블로그, SAP CPI와 SAP RAP에 대한 명확한 개념 정리: https://find-marshmello.tistory.com/95
- 이 블로그, SAP ERP 연동을 위한 비동기 전표 처리 시스템: https://find-marshmello.tistory.com/110
- 이 블로그, SAP NetWeaver Gateway란?: https://find-marshmello.tistory.com/96
- 이 블로그, [백엔드 심화] 재시도 폭주(Retry Storm)와 서킷 브레이커: https://find-marshmello.tistory.com/321
- 이 블로그, [백엔드 심화] 멱등성 키(Idempotency-Key) API: https://find-marshmello.tistory.com/300
