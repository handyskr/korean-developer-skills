# 데이터베이스 용어

| 영어 | 쓰는 말 |
|---|---|
| table | 테이블 |
| row | 행, 로우 |
| record | 레코드 |
| column | 컬럼 |
| foreign key | 외래 키, FK |
| unique index | UNIQUE INDEX |
| lock | 락 |
| pessimistic lock | 비관적 락 |
| lock contention | 락 경합 |
| conditional update | 조건부 UPDATE |
| scan | 스캔, 조회 |
| isolation level | 격리 수준 |
| READ COMMITTED, REPEATABLE READ, SERIALIZABLE, READ UNCOMMITTED | 영어 그대로 (「읽기 커밋」「반복 읽기」로 옮기지 않는다) |
| migration | 마이그레이션 |
| schema | 스키마 |
| semi-join | 세미 조인 |
| anti-join | 안티 조인 |

- table: DB 테이블만 "테이블"로 쓴다. 문서 안의 표는 "표"다.
- 세미 조인, 안티 조인: "반조인"으로 쓰지 않는다. 한국 개발자와 MySQL 자료는 "세미 조인"을 쓰고, "반조인"은 반(半)과 반(反)으로 모두 읽혀 세미 조인인지 안티 조인인지 헷갈린다. MySQL 전략 이름(FirstMatch, LooseScan, Materialization, DuplicateWeedout)은 영어 그대로 쓴다.

## 고칠 때 찾아볼 말

| 찾아볼 말 | 바꿀 말 |
|---|---|
| 표 (DB 테이블 뜻) | 테이블 |
| 줄 (행 뜻) | 행 |
| 열 | 컬럼 |
| 잠금 | 락 |
| 잠금 다툼 | 락 경합 |
| 잠그며 읽기 | 락을 걸고 읽기 |
| 훑다 | 스캔하다 |
| 조건부 갱신 | 조건부 UPDATE |
| 유일 인덱스 | UNIQUE INDEX |
| 반조인 | 세미 조인 (反 뜻이면 안티 조인) |
