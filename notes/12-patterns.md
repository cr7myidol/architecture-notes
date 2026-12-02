# 12. 자주 쓰는 패턴

| 패턴 | 쓰는 곳 | 노트 |
| --- | --- | --- |
| Strangler Fig | 모놀리스를 업무 단위로 교체 | [01](01-monolith-to-msa.md) |
| Transactional Outbox / Inbox | 서비스 간 이벤트 전달, 멱등 소비 | [02](02-events-outbox-inbox.md) |
| Database per Service | 서비스 경계 = 데이터 경계 | [03](03-database-per-service.md) |
| API Gateway | 라우팅, 인증, 크기·시간 제한 | [04](04-gateway-auth.md) |
| Feature Toggle | 경로별 전환 스위치, `DRY_RUN` 플래그 | [05](05-cutover-migration.md) |
| Queue + Worker | 원격 제어, 출금, 정산처럼 늦게 끝나는 일 | [06](06-ev-charging-platform.md), [10](10-layering.md) |
| Double-entry Ledger | 잔고 변동 기록 | [07](07-ledger.md) |
| Saga | 여러 단계에 걸친 결제·정산, 단계별 보상 | [07](07-ledger.md) |
| Ports and Adapters | 외부 연동 격리, 시험 대역 | [08](08-hexagonal.md) |
| Query Builder | SQL 문자열 조립 제거 | [11](11-persistence-query-builder.md) |

## 그 밖에 자주 쓰는 것

### 멱등 키

- 재시도될 수 있는 요청마다 고유 키
- 서버는 키를 고유 제약으로 저장, 중복이면 이전 결과 반환
- 결제·출금·발행 요청에 필수

### Cache-aside / Stale-While-Revalidate

- 조회 시 캐시 먼저, 없으면 원본 조회 후 적재
- 느린 집계는 낡은 값을 먼저 주고 뒤에서 갱신
- 무효화는 쓰기 경로 한 곳에서

### BFF

- 화면 종류(앱 / 운영 콘솔)마다 전용 API
- 인증 주체와 응답 모양이 달라 한 API로 묶지 않음

### 팩토리

- 생성 조건에 업무 의미가 있을 때(결제 수단별 청구 객체, 통신 방식별 세션)
- 조건 분기가 서비스 곳곳에 흩어지는 것 방지

### 두 사람 확인 (4-eyes)

- 잔고 조정, 출금 승인처럼 되돌리기 어려운 조작
- 요청자와 승인자 분리, 감사 기록

### 예약 저장본

- 외부에서 주기적으로 긁어 가는 무거운 조회
- 요청마다 계산하지 않고 일정 간격으로 만든 저장본 제공

## 쓰지 않는 것

- 구현이 하나뿐인 인터페이스
- 값이 바뀌지 않는 설정 항목
- 「나중을 위한」 추상화
- 빠진 식별자를 추정으로 메우는 보정 로직
