# 06. 충전 플랫폼 구조

## 구성

```mermaid
flowchart LR
  CP[충전기] <-->|OCPP WebSocket| WS[WebSocket 서버]
  WS <--> H[OCPP 처리 서버]
  H --> DB[(DB)]
  APP[사용자 앱] --> AAPI[앱 API]
  CON[운영 콘솔] --> CAPI[관제 API]
  AAPI --> DB
  CAPI --> DB
  CAPI -->|원격 제어 요청| H
  SCH[스케줄러] --> DB
  H --> N[알림 서비스]
  AAPI --> PG[결제 대행사]
```

- **WebSocket 서버**: 충전기 접속 유지, 메시지 중계. 여러 대일 때 접속 정보 공유 필요
- **OCPP 처리 서버**: 메시지 해석, 충전 세션·미터 값 저장, 응답 생성
- **앱 API / 관제 API 분리**: 인증 주체(회원 / 운영자)와 배포 주기가 다름
- **스케줄러**: 청구, 미수 처리, 외부 시스템 동기화
- **알림 서비스 분리**: 발송사 장애가 충전 처리로 번지지 않게

## OCPP 메시지

- 충전기 → 서버: BootNotification, Heartbeat, StatusNotification, Authorize, StartTransaction, MeterValues, StopTransaction
- 서버 → 충전기: RemoteStartTransaction, RemoteStopTransaction, ChangeConfiguration, SetChargingProfile, ReserveNow
- 요청·응답은 메시지 id로 짝지음. 응답 없는 요청은 시간 초과 처리

## 원격 제어

```mermaid
sequenceDiagram
  participant O as 운영 콘솔 / 앱
  participant C as 관제 API
  participant Q as 제어 요청 큐
  participant H as OCPP 서버
  participant P as 충전기
  O->>C: 원격 시작 요청
  C->>Q: 요청 적재 (대기)
  H->>Q: 꺼내기
  H->>P: RemoteStartTransaction
  P-->>H: Accepted
  P->>H: StartTransaction
  H->>Q: 결과 기록 (완료 / 실패)
```

- 요청 적재와 실제 발사는 분리. 적재 성공이 시작 성공은 아님
- 성공 판정은 충전기의 StartTransaction 수신 시점

## 인증 시험 대비

- 프로파일: Core, Smart Charging 필수. 선택 기능은 구현한 것만 신청
- 충전기 역할을 하는 자체 시험 도구로 사전 검증
- 보안: Basic 인증 + TLS, 인증서 상호 인증(mTLS)은 별도 포트

## 함정

- **오프라인 재전송**: 충전기가 끊겼다 붙으면 밀린 메시지를 한꺼번에 보냄. 시각은 메시지 안의 값을 기준으로
- **미터 값 누락**: 종료 시점 값만 오는 충전기도 있음. 진행 중 값이 없다고 오류로 보지 않기
- **접속 서버 다중화**: 원격 제어 요청이 그 충전기가 붙은 서버로 가야 함
- **결제**: 충전 종료와 결제 성공은 별개 사건. 실패 시 재청구·미수 잠금 흐름 필요
