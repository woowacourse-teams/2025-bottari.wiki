## ⚠️ 에러 요약

```bash
Caused by: java.sql.SQLNonTransientConnectionException:
Connection exception, SQL-server rejected establishment of SQL-connection,
message from server: "Too many connections"
```

- **의미**: MySQL 서버의 max_connections 한도를 초과해 **새 커넥션 생성이 거부된 상태**
- **원인**: DB 커넥션 고갈 (HikariCP 내부 고갈과는 다름)

---

## **💡 왜 테스트 환경에서 자주 발생할까?**

### **1️⃣ @DataJpaTest 마다 독립적인 HikariCP 풀 생성**

- @DataJpaTest 클래스마다 **독립된 Spring ApplicationContext**가 생성됨
- 각 컨텍스트는 **별도의 HikariCP 풀**을 가지며, DB에 커넥션을 요청
- 예시:
    - 5개 테스트 클래스 × maximum-pool-size=2 → 최대 10개 커넥션
    - 21개 테스트 클래스 × maximum-pool-size=10 → 최대 210개 커넥션

### **2️⃣ 실제 MySQL을 사용하는 테스트**

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
```

- H2 인메모리 DB가 아닌 **실제 MySQL**을 사용
- 따라서 모든 테스트가 **실제 DB 커넥션을 점유**

### **3️⃣ 병렬 테스트 실행**

- Gradle/JUnit이 병렬 실행 중이라면
    
    → 여러 @DataJpaTest 컨텍스트가 **동시에 실행**
    
    → 각 컨텍스트의 Hikari 풀들이 한꺼번에 DB 연결을 시도
    
    → MySQL의 max_connections(기본 151, 도커 환경에선 20~50) 초과
    

---

## **🧠 핵심 개념: Spring Test Context Cache**

Spring은 테스트 실행 시 **컨텍스트 캐시(Context Cache)** 를 사용함.

| **상황** | **결과** |
| --- | --- |
| 설정이 완전히 동일한 테스트 | 기존 컨텍스트 재사용 → 같은 Hikari 풀 공유 |
| 설정이 다름 (@Import, @MockBean, 프로퍼티 차이 등) | 새 컨텍스트 생성 → 새로운 Hikari 풀 생성 |

> 즉, 설정이 조금이라도 다르면 캐시 미스 → DB 커넥션 급증
> 

---

## **🔧 개선 방안**

### **1️⃣ @SpringBootTest로 전환** → **속도 저하**

서비스 전반/웹/보안/외부 빈까지 부팅되어 **무거움**. 이번 이슈의 직접 원인 차단보단 **테스트 비용 증가**가 커서 보류.

### **2️⃣ H2 인메모리로 전환** → **이미 MySQL로 구성 중**

실제 동작 환경과 동일하게 검증하려는 목적상 **MySQL 유지**. H2 전환은 스키마/쿼리 호환성 차이로 **오탐/미탐** 가능성.

### **3️⃣ JUnit 병렬 테스트 false** → **설정 후 실패 발생**

병렬을 끄면 이론상 커넥션 폭증은 줄지만, 현재 스위치 오프 시 **특정 테스트 실패**가 발생.

(테스트 간 순서/데이터 의존, 타임아웃/대기 로직 등 부수효과로 추정)

→ **우선 Hikari 상한 캡 + 컨텍스트 통일**로 안정화, 이후 원인 테스트를 개별 분리/보정 예정.

### **✅ HikariCP 풀 크기 제한 (선택)**

src/test/resources/application.yml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 2
      minimum-idle: 0
```

**효과:**

- 각 컨텍스트의 DB 연결 수를 제한해 전체 커넥션 총량 감소
- 테스트 21개 × maxPool=2 → 최대 42개 연결로 제한
- DB max_connections 초과 방지

---

## **📊 정리**

| **구분** | **설명** |
| --- | --- |
| **에러 원인** | MySQL의 커넥션 한도 초과 (DB 커넥션 고갈) |
| **주요 원인** | @DataJpaTest 별도 풀 생성 + 병렬 실행 + 실제 DB 사용 |
| **해결 방법** | HikariCP maximum-pool-size ↓, minimum-idle ↓ |
| **추가 팁** | 컨텍스트 설정 통일, 병렬 실행 최소화, H2로 전환 검토 |

## **✅ 결론**

> 테스트 클래스마다 별도의 HikariCP 풀을 생성하므로,
각 풀의 maximum-pool-size를 줄여
**전체 DB 커넥션 사용량을 제한**
“Too many connections” 에러를 효과적으로 방지할 수 있다.
>