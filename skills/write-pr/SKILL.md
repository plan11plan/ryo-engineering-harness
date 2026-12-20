---
name: write-pr
description: PR 제목과 본문을 Ryo의 방식으로 작성한다. PR을 올리거나, PR 설명을 써 달라거나, 올린 PR의 본문을 고쳐 달라는 요청에 사용한다.
---

# PR 작성

PR만 보고 핵심 내용과 해결 과정을 알 수 있게, 사람이 읽고 이해하기 좋은 구조로 PR을 쓴다. 구조가 PR마다 달라지지 않게 아래 구성을 그대로 따르고, 길어서 안 읽히는 일이 없게 쓴다. 완성된 모양은 같은 폴더의 [`example.md`](example.md)에 있다. 쓰기 전에 읽는다.

## 순서

1. 바뀐 내용을 읽는다. 기준 브랜치와의 diff, 커밋 기록, 연결된 이슈를 본다.
2. 목적이 둘 이상이면 PR을 나누자고 먼저 제안한다.
3. 코드만 봐서는 알 수 없는 것을 작성자에게 묻는다. 한 번에 모아서 묻는다.
   - 문제를 어떻게 발견했는가
   - 어떤 대안을 검토했고 왜 버렸는가
   - 무엇을 실제로 실행해 확인했는가
4. 아래 규칙대로 제목과 본문을 쓴다.
5. 올리기 전에 "올리기 전 확인"을 하나씩 본다.
6. 초안을 작성자에게 보여 준다. PR 생성과 push는 작성자가 하라고 한 뒤에 한다.

## 제목

- 무엇을 했는지 한 줄로 쓴다. 제목만 읽어도 어떤 문제를 어떻게 했는지 알 수 있어야 한다.
- 수치는 넣지 않는다. 수치는 "검증 결과"에 쓴다.
- "버그 수정", "리팩터링"처럼 대상이 없는 제목은 쓰지 않는다.

## 본문 구성

소제목은 아래 이름을 그대로, 이 순서로 쓴다.

| 소제목 | 쓰는 내용 | 빼도 되는 경우 |
|---|---|---|
| 요약 | 문제, 원인, 해결을 한 줄씩, 모두 세 줄. 여기만 읽어도 핵심을 알 수 있게 | 빼지 않는다 |
| 문제 상황 | 지금 구조가 어떻고, 그래서 무슨 일이 생기는지 | 문제를 고치는 PR이 아닐 때. 대신 "배경"으로 왜 필요한지 쓴다 |
| 문제 발견 | 무엇을 보다가 어떤 신호로 알게 됐는지, 어떻게 재현했는지 | 발견한 문제가 없을 때 |
| 원인 분석 | 원인과, 그것이 원인이라고 확인한 근거 | 발견한 문제가 없을 때 |
| 대안 검토 | 검토한 방법마다 한 줄. 버린 이유 또는 고른 이유 | 빼지 않는다 |
| 해결 방법 | 무엇을 바꿨는지, 그리고 일부러 바꾸지 않은 것 | 빼지 않는다 |
| 리뷰 순서 | 먼저 볼 파일부터 번호로. 의견이 필요한 지점 | 파일이 한두 개일 때 |
| 검증 결과 | 실행한 명령과 출력, 재현 전후 비교, 확인하지 않은 것 | 빼지 않는다 |
| 제외한 작업 | 이 PR에 넣지 않은 일과 그 일을 다룰 이슈 | 없을 때 |

- "요약"은 본문 맨 위에 둔다. `문제:`, `원인:`, `해결:`로 시작하는 불릿 세 개로 쓰고 한 줄을 넘기지 않는다. 문제를 고치는 PR이 아니면 `배경:`, `변경:`, `확인:`으로 쓴다.
- 접기(`<details>`)는 절대 쓰지 않는다. 구조도와 코드도 펼친 채로 둔다. 길면 접지 말고 줄인다.
- 문제를 적으면 어떻게 발견했는지까지 적는다. 발견 경로를 모르면 지어내지 않고 작성자에게 묻는다.
- "대안 검토"에서 버린 안은 "제외", 고른 안은 "채택"으로 끝낸다. 검토한 대안을 모르면 작성자에게 묻는다.
- 이슈는 "문제 상황" 끝에 `Closes #번호`로 연결한다.

## 문체

- 소제목은 짧은 명사구로 쓴다. "어떤 문제가 있었나" 같은 질문형은 쓰지 않는다.
- 불릿은 명사형으로 끝낸다. 예: "~하는 구조", "~을 확인", "~로 감소", "~하지 않음"
- 명사를 길게 잇지 않고 실제 행동을 동사로 푼다. 예: "재시도 시" 대신 "재시도할 때"
- 낱말 사이에 가운뎃점을 쓰지 않고 쉼표나 조사로 잇는다. 긴 가로줄로 부연하지 않는다.
- 수치에는 분모, 단위, 측정 환경을 붙여 쓴다. 예: "로컬에서 80건 중 3건"
- 로컬에서 확인한 것을 운영 결과처럼 쓰지 않는다. 한 번 측정한 값을 "유지했다"고 쓰지 않는다.

## 구조도

"문제 발견", "대안 검토", "해결 방법"에는 mermaid 그림을 같이 넣는다. 글만으로는 흐름을 따라가기 어렵기 때문이다.

- 무엇이 무엇과 연결되는지를 보여 줄 때는 `graph LR`을 쓴다.
- 순서와 타이밍이 핵심이면 `sequenceDiagram`을 쓴다. 재시도, 중복 수신, 경쟁 상태, 트랜잭션 경계가 그렇다.
- 흐름이 바뀌지 않는 PR에는 넣지 않는다. 오타, 설정값, 이름 변경이 그렇다.
- 노드와 참여자 이름은 읽은 코드에 실제로 있는 클래스와 컴포넌트 이름만 쓴다. 짐작해서 그리지 않는다.

### `graph LR` 기준 예시

```mermaid
graph LR
    subgraph "commerce-api JVM"
        A[Facade] -->|publishEvent| B[ApplicationEvent]
        B -->|AFTER_COMMIT + @Async| C[LikeCountHandler]
        B -->|AFTER_COMMIT + @Async| D[UserActivityHandler]
        C -.->|fire-and-forget| K[Kafka]

        A -->|saveAndPublish| E[OutboxEventService]
        E -->|같은 TX| F[(outbox_events)]
        E -->|afterCommit| K
    end

    subgraph "commerce-streamer JVM"
        K --> G[CatalogEventConsumer]
        K --> H[OrderEventConsumer]
        K --> I[CouponIssueConsumer]
    end
```

- 프로세스 단위로 `subgraph`를 묶는다.
- 화살표마다 호출 방식이나 조건을 라벨로 적는다.
- 전달이 보장되지 않는 경로는 점선으로 그린다.
- DB 테이블은 원통 모양으로 그린다.

### `sequenceDiagram` 기준 예시

참여자는 컴포넌트 중심으로 잡는다.

```mermaid
sequenceDiagram
    participant Kafka
    participant Consumer
    participant IdempotentProcessor
    participant DB

    Kafka->>Consumer: 메시지 수신 (eventId=abc)
    Consumer->>IdempotentProcessor: process(eventId=abc, handler)
    IdempotentProcessor->>DB: existsByEventId("abc")?
    DB-->>IdempotentProcessor: false (최초)
    IdempotentProcessor->>IdempotentProcessor: handler.run() — 비즈니스 로직
    IdempotentProcessor->>DB: event_handled INSERT (같은 TX)
    Consumer->>Kafka: ack.acknowledge()

    Note over Kafka,DB: 같은 메시지 재수신 시 (리밸런싱, Outbox 재발행 등)

    Kafka->>Consumer: 메시지 재수신 (eventId=abc)
    Consumer->>IdempotentProcessor: process(eventId=abc, handler)
    IdempotentProcessor->>DB: existsByEventId("abc")?
    DB-->>IdempotentProcessor: true (이미 처리됨)
    Note over IdempotentProcessor: SKIP — handler 실행 안 함
    Consumer->>Kafka: ack.acknowledge()
```

- 메시지에는 실제 메서드 호출과 값을 적는다.
- 응답은 점선 화살표로 그린다.
- 장면이 바뀌는 곳과 건너뛴 동작은 `Note`로 표시한다.
- 정상 흐름 뒤에 문제가 되는 흐름을 같은 그림에 이어서 그린다.

## 코드 발췌

- 핵심 부분은 코드를 발췌해 같이 넣는다. 원인이 된 코드와 고친 코드가 대상이다.
- 실제 코드에서 가져온다. 설명하려고 코드를 새로 지어내지 않는다.
- 전체가 아니라 핵심 몇 줄만 넣는다. 관계없는 줄은 줄이되 뜻이 달라지지 않게 한다.
- 첫 줄에 파일 이름과 수정 전인지 후인지를 주석으로 적는다.

## 지어내지 않는 것

- 실행하지 않은 테스트를 실행했다고 쓰지 않는다. 확인하지 않은 것은 확인하지 않았다고 쓴다.
- 발견 경로, 검토한 대안, 측정 수치는 작성자가 준 것과 실제 출력만 쓴다.
- 팀 성과를 개인 성과로, 제안을 도입으로, 단일 측정을 개선으로 바꾸지 않는다.

## 올리기 전 확인

- 제목만 읽고 무엇을 했는지 알 수 있는가
- 제목에 수치가 없는가
- 맨 위에 세 줄 요약이 있고, 요약만 읽어도 문제와 해결을 알 수 있는가
- 접기(`<details>`)를 쓰지 않았는가
- 문제를 적었다면 발견 경로가 있는가
- "대안 검토"가 있고 안마다 이유가 붙어 있는가
- 그림의 이름이 모두 실제 코드에 있는가
- 발췌한 코드가 지금 diff와 같은가
- "검증 결과"의 출력이 실제로 실행한 것인가
- 리뷰 중에 내용이 바뀌었다면 본문도 고쳤는가
