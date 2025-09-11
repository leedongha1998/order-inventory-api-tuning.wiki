# ID 전략 vs SEQUENCE 전략 — 비교 결과
주문 생성 api 를 500 req/s, connection pool size = 20, thread pool size = 100으로 설정하여 k6로 부하테스트를 진행하였다.

## 결론
- SEQUENCE가 p95·p99·평균 지연을 **25~29%** 낮춤.
- 대신 커넥션 풀 **대기(pending) 급증**(0 → 176). 풀 포화 신호.

## 원인
- **IDENTITY**: 행마다 DB가 키 생성 → **JDBC 배치 불가** → 라운드트립↑, flush 경합↑ → 지연↑.
- **SEQUENCE(+allocationSize)**: 애플리케이션이 ID **선할당** → **배치 INSERT 가능** → 라운드트립↓ → 지연↓.  
  부작용: 배치로 트랜잭션이 굵어져 커넥션 점유가 순간 집중 → **pending 증가**.

## 두 전략의 동작 차이

### Identity
Identity의 경우 각 INSERT마다 아래 과정을 반복
1. getConnection()을 통해 커넥션 획득
2. INSERT INTO orders (...) RETURNING id 실행
3. PostgreSQL이 내부 시퀀스에서 ID 생성 후 즉시 반환
4. 즉시 커넥션 반환 (트랜잭션이 짧음)

=> 식별자 확보를 위해 엔티티별 즉시 insert가 필요해 배치를 묶지 못한다.

### Sequence
Sequence의 경우 allocationSize와 batch_size 설정에 따라 다음과 같이 동작합니다.
1. 필요 시점에만 `nextval('orders_seq')` 1회 호출 → `allocationSize=N` 만큼 **ID 블록 선할당**, 블록 소진되면 다시 1회 호출하여 다음 블록 확보.
2. `persist/save` 시 선할당된 ID를 **즉시 할당**. 아직 DB 왕복하지 않는다.
3. 동일 SQL은 영속성 컨텍스트에 누적.
4. flush 시점에 커넥션을 잡고 배치 INSERT 전송.
5. 커밋 전 마지막 flush 수행.

### flush 시 sql 실행 방식 차이

```java 
// Identity
  @Transactional
  public void createMany(int n) {
    for (int i = 0; i < n; i++) {
      Order o = Order.newOf(...);
      em.persist(o); // 영속화만. ID는 DB가 INSERT 시점에 부여됨.
      // → flush(커밋 시점)에서 INSERT가 '한 건씩' 실행됨(JDBC 배치 불가).
    }
    // 명시적 flush 없어도 트랜잭션 종료 시 flush+commit
  }

// Sequence
@Transactional
public void createMany(int n) {
 final int BATCH = 100; // hibernate.jdbc.batch_size와 일치
 for (int i = 0; i < n; i++) {
  Order o = Order.newOf(...);
  em.persist(o); // Hibernate가 시퀀스를 블록 선할당 → ID 미리 확정
  if ((i + 1) % BATCH == 0) {
   em.flush();  // 여기서 다건 INSERT가 '배치'로 전송됨
   em.clear();  // 메모리 사용 안정화
  }
 }
 em.flush();
 em.clear();
}
```



## 핵심 지표 비교
| 항목 | IDENTITY | SEQUENCE | 차이 |
|---|---:|---:|---:|
| p95 (ms) | 3,985.98 | 2,850.44 | **-28.49%** |
| p99 (ms) | 4,937.75 | 3,683.19 | **-25.41%** |
| avg (ms) | 743.07 | 543.55 | **-26.85%** |
| RPS | 411.22 | 413.50 | +0.55% |
| spring-app CPU avg | 346.33% | 352.05% | +1.65% |
| Postgres CPU avg | 65.53% | 72.16% | +10.12% |
| Hikari (active/idle/pending) | 5 / 15 / **0** | **20 / 0 / 176** | 풀 포화 |



