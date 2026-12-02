# 02. 서비스 간 이벤트

## 문제

- DB 저장과 메시지 발행은 한 트랜잭션으로 묶이지 않음
- 저장만 되고 발행 실패 → 다른 서비스가 변경을 모름
- 발행만 되고 저장 롤백 → 없는 데이터에 대한 이벤트

## 선택

- **Transactional Outbox**: 업무 데이터와 이벤트를 같은 트랜잭션으로 DB에 저장, 별도 릴레이가 발행
- **Inbox**: 소비 쪽은 이벤트 id로 중복 차단
- 전달 보장 수준: at-least-once + 소비자 멱등

## 구조

```mermaid
sequenceDiagram
  participant A as 서비스 A
  participant DA as DB A (업무 + outbox)
  participant R as 릴레이
  participant Q as 메시지 브로커
  participant B as 서비스 B
  participant DB as DB B (업무 + inbox)
  A->>DA: 업무 저장 + outbox 행 (한 트랜잭션)
  R->>DA: 미발행 행 조회 (SKIP LOCKED)
  R->>Q: 발행
  R->>DA: 발행 완료 표시
  Q->>B: 전달
  B->>DB: inbox에 event_id 삽입 (PK 충돌이면 건너뜀)
  B->>DB: 업무 반영 (같은 트랜잭션)
```

## 이벤트 봉투

| 필드 | 용도 |
| --- | --- |
| id | 멱등 키 |
| type | `도메인.사건` 형식, 라우팅 키 |
| occurred_at | 발생 시각(UTC) |
| producer | 발행 서비스 |
| actor | 행위자 |
| version | 스키마 버전 |
| data | 본문 |

## 함정

- **릴레이 다중 실행**: `FOR UPDATE SKIP LOCKED` 없이는 같은 행 중복 발행
- **순서**: 브로커는 순서 미보장. 소비자가 `occurred_at` 또는 버전으로 뒤늦은 이벤트 무시
- **독 메시지**: 재시도 횟수 초과 시 DLQ로. DLQ 적재량에 경보
- **큐 종류 변경**: 큐 타입을 바꾸면 기존 큐와 선언 충돌. 전 소비자가 연결 실패. 메시지 보존 이전 절차 필요
- **공용 라이브러리 유혹**: outbox/inbox 코드를 공용 패키지로 묶으면 서비스 간 배포 결합 발생. 서비스마다 복사해 유지
