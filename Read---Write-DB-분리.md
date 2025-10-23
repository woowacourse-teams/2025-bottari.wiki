## 💡 왜 분리하는가?

대부분의 서비스는 **읽기(Read)** 요청이 **쓰기(Write)**보다 훨씬 많습니다.

이때, **읽기 전용 Replica(DB 복제본)**를 확장하면 **부하 분산**과 **가용성 향상**을 동시에 얻을 수 있습니다.

---

## ⚙️ 구조 개요

```sql
[App Server]
├── Write 요청 → Primary(DB Master)
└── Read 요청  → Replica(DB Slave)
```

- **Primary(DB Master)**: 모든 쓰기/갱신 트랜잭션 수행
- **Replica(DB Slave)**: Primary로부터 복제(Replication)된 데이터로 읽기 전용 처리
- **Replication 방식**: 비동기 복제(일반적)

---

## 🚀 장점

| 구분 | 설명 |
| --- | --- |
| **성능 향상** | 읽기 부하를 여러 Replica에 분산시켜 응답 속도 향상 |
| **확장성(Scalability)** | Replica 개수를 늘려 수평 확장 가능 |
| **가용성(Availability)** | Replica 장애 시 다른 Replica로 자동 우회 가능 |
| **업무 분리** | 분석·배치·리포트 등 부하 큰 쿼리를 Replica로 분리 |

---

## ⚠️ 고려해야 할 점

| 항목 | 설명 |
| --- | --- |
| **Replication Lag** | Primary 쓰기 후 Replica 반영까지 지연 발생 가능 |
| **일관성 이슈** | 최신 데이터가 필요한 요청은 반드시 Primary에서 조회 |
| **라우팅 로직 필요** | `@Transactional(readOnly = true)` 여부로 Primary/Replica 자동 분기 |
| **Primary 단일 병목** | 여전히 쓰기 경로는 Primary에 집중되므로 Failover 설계 필요 |

---

## 🧩 보따리 적용 시나리오 예시

- **템플릿 탐색 / 해시태그 검색** → Replica에서 조회
- **템플릿 생성 / 수정 / 좋아요 반영** → Primary에 반영
- **읽기 비중이 높은 트래픽**에 대해 확장성 높은 구조 확보

---

## 📊 모니터링 포인트

- Replica 지연(`Seconds_Behind_Master`)
- HikariCP 풀 사용률 (active / idle)
- Primary 락 대기 시간 및 슬로우 쿼리
- 장애 시 자동 Failover 동작 여부

---

## ✅ 정리

> Read/Write 분리는 읽기 트래픽이 많은 서비스의 확장성과 가용성을 극대화하는 핵심 아키텍처 전략이다.
> 
> 
> 다만, 일관성 관리와 Failover 설계를 함께 고려해야 안정적인 구조로 자리잡는다.
>