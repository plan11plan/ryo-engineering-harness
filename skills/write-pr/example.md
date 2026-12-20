# PR 예시

모양을 보여 주려고 만든 예시다. 내용, 수치, 코드는 실제 프로젝트의 것이 아니다. 다른 PR에 이 예시의 경험이나 수치를 가져다 쓰지 않는다.

아래 줄부터가 PR 제목과 본문이다.

---

# 수집 재시도 때 늦게 도착한 응답이 성공 결과를 덮어쓰는 문제 수정

## 요약

- 문제: 수집을 재시도하면 늦게 도착한 이전 응답이 이미 저장한 성공 결과를 실패로 바꿈
- 원인: 응답이 도착한 순서대로 저장하고 어느 시도의 응답인지 구분하지 않음
- 해결: 요청마다 시도 번호를 붙이고 이전 시도의 응답은 저장하지 않음

## 문제 상황

- 수집 요청이 5초 안에 응답하지 않으면 같은 요청을 다시 보내는 구조
- 재시도가 성공해 결과를 저장한 뒤, 첫 번째 요청의 실패 응답이 늦게 도착하면 저장된 성공 결과가 실패로 바뀜

Closes #142

## 문제 발견

- 매일 오전 수집 결과 알림에서 실패 3건을 보고 로그를 확인
- 3건 모두 재시도 성공 로그가 있는데도 DB에는 실패로 저장된 것을 발견
- 로컬에서 80건을 수집하며 응답을 3초 늦추자 같은 현상이 3건 재현됨

```mermaid
sequenceDiagram
    participant CollectScheduler
    participant ExhibitionApi
    participant CollectResultWriter
    participant DB

    CollectScheduler->>ExhibitionApi: fetch(exhibitionId=17) 1차 요청
    Note over CollectScheduler,ExhibitionApi: 5초 동안 응답 없음
    CollectScheduler->>ExhibitionApi: fetch(exhibitionId=17) 2차 요청
    ExhibitionApi-->>CollectResultWriter: 2차 응답 (성공)
    CollectResultWriter->>DB: save(status=SUCCESS)

    Note over CollectScheduler,DB: 1차 요청의 응답이 뒤늦게 도착

    ExhibitionApi-->>CollectResultWriter: 1차 응답 (실패)
    CollectResultWriter->>DB: save(status=FAILED)
    Note over DB: 성공 결과가 실패로 바뀜
```

## 원인 분석

- 응답이 도착한 순서대로 저장하고, 어느 시도의 응답인지 구분하지 않는 것이 원인
- 실패로 저장된 3건의 로그에서 첫 번째 요청의 응답이 두 번째 요청보다 늦게 도착한 것을 확인

```java
// CollectResultWriter.java (수정 전)
public void write(CollectResult result) {
    repository.save(result);   // 시도 순서를 확인하지 않고 저장
}
```

## 대안 검토

- 늦게 도착한 응답을 받지 않도록 1차 요청을 취소하는 방법: 외부 API가 이미 처리를 시작했으면 취소할 수 없어 제외
- 성공 결과는 덮어쓰지 않는 방법: 재수집으로 실패가 최신 상태인 경우를 구분할 수 없어 제외
- 시도 번호를 붙여 비교하는 방법: 어느 응답이 최신인지 저장 시점에 판단할 수 있어 채택

## 해결 방법

- 요청을 보낼 때마다 몇 번째 시도인지 번호를 부여
- 저장할 때 번호를 비교해, 이미 저장된 결과보다 이전 시도의 응답은 저장하지 않고 로그에 기록
- 재시도 횟수와 타임아웃 값은 변경하지 않음

```java
// CollectResultWriter.java (수정 후)
public void write(CollectResult result) {
    int saved = repository.findAttempt(result.exhibitionId());
    if (result.attempt() < saved) {
        log.info("이전 시도의 응답이라 저장하지 않음: attempt={}", result.attempt());
        return;
    }
    repository.save(result);
}
```

```mermaid
sequenceDiagram
    participant CollectScheduler
    participant ExhibitionApi
    participant CollectResultWriter
    participant DB

    CollectScheduler->>ExhibitionApi: fetch(exhibitionId=17, attempt=1)
    Note over CollectScheduler,ExhibitionApi: 5초 동안 응답 없음
    CollectScheduler->>ExhibitionApi: fetch(exhibitionId=17, attempt=2)
    ExhibitionApi-->>CollectResultWriter: attempt=2 응답 (성공)
    CollectResultWriter->>DB: findAttempt(17)
    DB-->>CollectResultWriter: 0 (저장된 결과 없음)
    CollectResultWriter->>DB: save(status=SUCCESS, attempt=2)

    Note over CollectScheduler,DB: attempt=1 응답이 뒤늦게 도착

    ExhibitionApi-->>CollectResultWriter: attempt=1 응답 (실패)
    CollectResultWriter->>DB: findAttempt(17)
    DB-->>CollectResultWriter: 2
    Note over CollectResultWriter: SKIP, 저장하지 않고 로그에 기록
```

## 리뷰 순서

1. `CollectResultWriter.java`: 이전 시도의 응답을 저장하지 않는 조건
2. `CollectCommand.java`: 시도 번호 필드 추가
3. 나머지 두 파일은 테스트

- 같은 번호의 응답이 두 번 도착하면 지금은 나중에 도착한 응답을 저장. 먼저 도착한 응답을 유지하는 편이 나은지 의견 필요

## 검증 결과

```
$ ./gradlew test --tests '*CollectResultWriterTest'
CollectResultWriterTest > 늦게 도착한 이전 시도 결과는 저장하지 않는다 PASSED
CollectResultWriterTest > 같은 시도 번호는 나중 결과를 저장한다 PASSED
BUILD SUCCESSFUL in 6s
```

- 로컬에서 응답을 3초 늦춰 재현, 80건 중 실패로 저장된 건수가 수정 전 3건에서 수정 후 0건으로 감소
- 운영 환경에서는 확인하지 않음

## 제외한 작업

- 저장하지 않은 응답의 건수를 지표로 집계하는 작업은 #145에서 진행
