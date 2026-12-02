# 11. 영속성 규칙 — 쿼리 빌더

## 원칙

- 저장소 계층에서 SQL 문자열 조립 대신 **프로젝트의 쿼리 빌더** 사용
- 연산자는 문자열(`"="`, `">="`)이 아니라 **타입 있는 연산자**로
- 빌더에 필요한 기능이 없으면 빌더를 먼저 확장한 뒤 사용
- 값은 항상 바인딩. 문자열 삽입 금지

## 모양

```java
// 문자열 조립 — 금지
String sql = "SELECT * FROM orders WHERE user_id = " + userId + " AND amount >= " + min;

// 쿼리 빌더 + 타입 연산자
Query q = QueryBuilder.select("orders")
    .where("user_id", Op.Equal, userId)
    .andWhere("amount", Op.GreaterThanOrEqual, min)
    .andWhere("status", Op.In, List.of(PAID, SETTLED))
    .orderBy("created_at", Sort.DESC)
    .limit(50)
    .build();
```

| 연산자 | 의미 |
| --- | --- |
| `Op.Equal` / `Op.NotEqual` | 같다 / 다르다 |
| `Op.GreaterThan` / `Op.GreaterThanOrEqual` | 초과 / 이상 |
| `Op.LessThan` / `Op.LessThanOrEqual` | 미만 / 이하 |
| `Op.In` / `Op.Like` / `Op.IsNull` | 포함 / 부분 일치 / 널 |

## 함께 지키는 것

- 행 → 객체 변환이 길어지면 전용 매퍼 클래스로 분리
- `updated_at` 갱신처럼 반복되는 표현은 기존 도우미 재사용
- 타입 안전 SQL 도구(jOOQ 등)를 쓰는 저장소는 생성 코드를 커밋해 DB 없이 빌드
- 스키마 변경은 앱 저장소가 아니라 마이그레이션 저장소에서

## 강제

- 구조 시험으로 검사: 저장소 계층 밖의 SQL 문자열, f-string·문자열 덧셈으로 만든 쿼리
- 가드를 넣으면 한 줄짜리·여러 줄짜리 위반 예를 모두 넣어 잡히는지 확인
- 잔고·원장·정산 변경은 코드 검토만으로 끝내지 않고 실제 데이터 대사 쿼리로 확인

## 쿼리 성능

- 느린 쿼리는 통계(`pg_stat_statements`)에서 총 시간 순으로 선정
- 실행 계획으로 순차 탐색·정렬·임시 파일 확인
- JSON 컬럼 내부 값으로 거르는 목록 쿼리는 생성 컬럼 또는 표현식 인덱스 검토
