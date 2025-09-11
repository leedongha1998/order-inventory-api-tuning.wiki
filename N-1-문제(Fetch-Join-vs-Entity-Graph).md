# 내 주문 목록 조회 튜닝 비교 (Pool=20, Thread=100, RPS=1000)

## k6 Latency / Throughput

| 시나리오         | p95 (ms) | p99 (ms) | Avg (ms) | Req/s  | 오류 |
|------------------|----------|----------|----------|--------|------|
| 1. N+1 발생      | 3756.91  | 5207.80  | 1790.67  | 666.08 | 48   |
| 2. Fetch Join    | 4691.41  | 6057.44  | 1980.35  | 613.56 | 83   |
| 3. EntityGraph   | 3341.46  | 4413.51  | 2096.15  | 588.50 | 217  |

**p95/p99 기준 성능**  
- EntityGraph가 가장 빠름 (p95 **3341ms** vs FetchJoin **4691ms**)  
- Fetch Join은 오히려 N+1보다 지연이 더 커짐  
- 평균 처리량(req/s)은 N+1이 가장 높지만, **tail latency(고지연 요청)** 가 심각  

---

## System Metrics (spring-app / postgres)

| 시나리오         | App CPU p95 (%) | App Mem (MiB) | DB CPU p95 (%) | TPS  |
|------------------|-----------------|---------------|----------------|------|
| 1. N+1 발생      | 545.94          | 818 / 7794    | 125.29         | 5.86 |
| 2. Fetch Join    | 562.75          | 823 / 7794    | 127.41         | 5.79 |
| 3. EntityGraph   | 498.21          | 826 / 7794    | 114.89         | 6.20 |

**리소스 효율**  
- EntityGraph가 CPU 사용량(특히 DB CPU)을 줄이고 TPS를 소폭 향상  
- Fetch Join은 CPU와 메모리를 더 많이 소모하면서 latency도 악화  

---

## 동작 원리 분석

### 1. N+1 발생 (Baseline)
- **동작**: Orders 조회 후 → OrderItems 개별 쿼리 → Product 개별 쿼리 → 다수의 SELECT 반복  
- **장점**: 각 쿼리가 작아 빠르게 실행, DB 부하 분산  
- **단점**: 쿼리 수 폭발, 네트워크 round trip 증가 → **tail latency 상승**  

---

### 2. Fetch Join
- **동작**: `JOIN FETCH` 로 Orders + Items + Products를 한 방에 가져옴  
- **장점**: SQL 호출 횟수 최소화 (보통은 빠름)  
- **단점**:  
  - **데이터 중복**: Order에 Item이 여러 개면 Order row가 중복 → ResultSet 커짐  
  - **Pagination 제약**: DISTINCT + 정렬 처리 → 메모리 부하 증가  
- **결과**: 쿼리 무거워져서 **p95/p99가 오히려 N+1보다 나빠짐**  

---

### 3. EntityGraph + BatchSize
- **동작**:  
  - `@EntityGraph` 로 1차 로딩 시 연관 엔티티도 한 번에 가져옴  
  - `@BatchSize` 로 Product 로딩 시 `WHERE id IN (...)` 형태로 배치 조회  
- **장점**:  
  - N+1 방지 + Fetch Join처럼 row 폭발 없음  
  - DB는 다수 Product를 **IN 절 한 번**으로 가져옴 → 효율적  
  - CPU 사용률 감소, tail latency 개선 (p95=3341ms)  
- **단점**: Batch size 설정 잘못하면 성능 영향 가능 (너무 크면 IN 절 부담)  

---

## 결론
- **N+1**: 단일 쿼리들은 가볍지만, 수십/수백 개 실행되면서 tail latency 증가  
- **Fetch Join**: 쿼리 횟수는 줄었으나 row 폭발로 성능 악화  
- **EntityGraph + BatchSize**: Fetch Join의 단점을 피하면서도 N+1 제거 → 가장 안정적 성능  

따라서 **EntityGraph + BatchSize** 가 주문 목록 조회 API에 최적.  
특히 **페이징이 필요한 경우 Fetch Join은 피하는 것이 좋을 것 같다**.

=> Fetch Join의 경우 Hibernate가 **모든 데이터를 메모리에 로드** 후 애플리케이션에서 페이징 처리하기에 OutOfMemoryError 위험이 있을 수 있다. <br>
=> EntityGraph는 요청한 페이지 크기만큼만 메모리에 로드하기 때문에 대용량 데이터셋에서도 안정적이다.
