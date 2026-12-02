# architecture-notes

백엔드 아키텍처를 실제로 만들고 옮기면서 정리한 노트. 책 요약이 아니라 적용해 본 구조, 고른 이유, 겪은 함정 위주.

| 노트 | 내용 |
| --- | --- |
| [01. 모놀리스에서 MSA로](notes/01-monolith-to-msa.md) | 한 번에 갈아엎지 않고 업무 단위로 옮기는 순서 |
| [02. 서비스 간 이벤트](notes/02-events-outbox-inbox.md) | outbox / inbox, 멱등 처리, DLQ |
| [03. 서비스별 DB와 마이그레이션](notes/03-database-per-service.md) | DB 경계, 스키마 버전 관리, 인스턴스 통합 |
| [04. 게이트웨이와 인증](notes/04-gateway-auth.md) | 토큰 발급 한 곳, 갱신 토큰 회전, 도난 탐지 |
| [05. 무중단 전환과 데이터 이관](notes/05-cutover-migration.md) | 전환 절차, 값 대조, 되돌리기 |
| [06. 충전 플랫폼 구조](notes/06-ev-charging-platform.md) | OCPP 통신 서버, 관제, 앱 API, 원격 제어 큐 |
| [07. 원장 설계](notes/07-ledger.md) | 복식 분개, 단일 기록 경로, 오프라인 결제 정산 |
| [08. 헥사고날 구조](notes/08-hexagonal.md) | 포트와 어댑터, 외부 연동 격리 |
| [09. 배포와 관측](notes/09-deploy-observability.md) | 3단계 승격, 배포 게이트, 지표·로그·경보 |
| [10. 계층과 패키지 규칙](notes/10-layering.md) | domain / application / infrastructure, API와 워커 분리 |
| [11. 영속성 규칙 — 쿼리 빌더](notes/11-persistence-query-builder.md) | 타입 연산자, 매퍼 분리, SQL 가드 |
| [12. 자주 쓰는 패턴](notes/12-patterns.md) | 패턴 목록과 쓰는 곳, 쓰지 않는 것 |
| [13. 작업 규칙](notes/13-working-rules.md) | 계약, 시험, 검증, 커밋, 문서 |

## 쓰는 기준

- 구조마다 문제 → 선택 → 구조 → 함정 순서
- 써 본 것만 기록
- 회사·서비스 이름, 주소, 수치는 적지 않음
