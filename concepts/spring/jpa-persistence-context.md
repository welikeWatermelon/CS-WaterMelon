# JPA 영속성 컨텍스트 · 1차 캐시 · 변경 감지

## 한 줄 요약

영속성 컨텍스트는 **엔티티를 관리하는 공간**이에요. 보통 트랜잭션 하나와 수명이 같아요. 조회한 엔티티를 캐시해 두고, 바뀐 것을 모아 두었다가 flush 때 DB로 보내요.

## 🔑 키워드 정리 (면접 답변용)

1. 영속성 컨텍스트 = **1차 캐시 + 쓰기 지연 SQL 저장소 + 스냅샷**
2. 같은 트랜잭션에서 같은 ID 조회 → **SELECT 1번**, `==` 동일성 보장
3. 값만 바꾸면 **flush 때 스냅샷과 비교** → UPDATE 자동 생성 (변경 감지 = 더티체킹)
4. **flush = 동기화**(SQL 전송), 1차 캐시는 유지. 비우는 건 `clear()`
5. 자동 flush: **커밋 직전, JPQL 실행 직전**

핵심 단어: `1차 캐시` · `동일성` · `스냅샷` · `더티체킹` · `쓰기 지연` · `flush ≠ 커밋`

## 영속성 컨텍스트 안에 있는 것

| 구성 | 하는 일 |
|---|---|
| 1차 캐시 | `@Id` → 엔티티 맵. 있으면 DB를 안 가고 바로 반환 |
| 쓰기 지연 SQL 저장소 | INSERT·UPDATE·DELETE SQL을 모아 뒀다가 flush 때 전송 |
| 스냅샷 | 엔티티가 처음 들어왔을 때의 상태 복사본. 변경 감지의 비교 기준 |

```java
@Transactional
public void find() {
    Member m1 = repo.findById(1L).get(); // DB 조회 → 1차 캐시에 저장
    Member m2 = repo.findById(1L).get(); // 1차 캐시에서 반환, SELECT 없음
    System.out.println(m1 == m2);        // true
}
```

## 변경 감지 (Dirty Checking)

**변경 감지 = 더티체킹**, 같은 말이에요. Dirty는 처음 상태와 달라진, "더러워진" 상태를 뜻해요.

```java
@Transactional
public void rename(Long id) {
    Member m = repo.findById(id).get(); // 스냅샷 저장 (name="철수")
    m.setName("수박");                   // 객체만 바뀜, 쿼리 없음
}                                        // 커밋 → flush → 스냅샷 비교 → UPDATE
```

흐름: `setName()` → (아무 일 없음) → **flush** → 스냅샷과 비교 → UPDATE 생성 → 쓰기 지연 저장소 → DB 전송 → 커밋

- 그래서 JPA에는 `update()` 메서드가 따로 없어요
- 기본 UPDATE는 **전체 컬럼** SET이에요(SQL 모양이 같아 재사용하기 좋음). 바뀐 컬럼만 보내려면 `@DynamicUpdate`
- `readOnly = true`면 FlushMode.MANUAL이고 **스냅샷도 안 만들어서** 더티체킹 비용이 사라져요

## flush vs clear vs commit

| | 하는 일 | 1차 캐시 | 롤백 가능? |
|---|---|---|---|
| `flush()` | 쌓인 SQL을 DB로 전송(동기화) | **유지** | 가능 |
| `clear()` | 1차 캐시 비우기 | 비움 | - |
| commit | flush 후 트랜잭션 확정 | (트랜잭션 끝나면 함께 종료) | 불가 |

> 변기 물 내리듯 **쌓인 SQL을 DB로 흘려보내는 것**이 flush예요. 캐시를 비우는 게 아니에요.

### flush가 일어나는 시점

1. 트랜잭션 **커밋** 직전
2. **JPQL 실행 직전** (FlushMode.AUTO, 기본값)
3. `em.flush()` 직접 호출

JPQL은 1차 캐시를 거치지 않고 DB로 바로 가요. 먼저 flush하지 않으면 방금 `persist`한 엔티티가 조회 결과에서 빠져요. `findById`는 1차 캐시부터 보기 때문에 flush를 안 해요.

```java
em.persist(memberA);                                   // INSERT는 저장소에 대기
em.createQuery("select m from Member m").getResultList(); // 직전에 자동 flush → memberA 포함
```

## ⚠️ "프록시"는 두 가지 개념이에요

Spring과 JPA를 같이 쓰면 "프록시"가 **서로 다른 두 가지**를 가리켜요. 헷갈리지 않게 구분해 두세요.

| | ① @Transactional 프록시 (Spring AOP) | ② 엔티티 프록시 (JPA/Hibernate) |
|---|---|---|
| 무엇을 감싸나 | **서비스 빈** | **엔티티** |
| 만드는 쪽 | Spring (CGLIB / JDK 동적 프록시) | Hibernate (바이트코드 조작) |
| 언제 생기나 | 앱 시작 시 빈마다 1개 | `LAZY` 연관관계, `getReferenceById()` |
| 하는 일 | 트랜잭션 시작·커밋·롤백 → **영속성 컨텍스트 수명 결정** | 진짜 엔티티 대신 들어가 있다가 **실제로 쓸 때 SELECT** |
| 관련 주제 | 내부 호출 시 트랜잭션 안 먹음 | N+1, fetch join, `LazyInitializationException` |

영속성 컨텍스트와의 관계:

- ①은 영속성 컨텍스트를 **언제 열고 닫을지**를 정해요 (트랜잭션 시작 = 생성, 종료 = 소멸)
- ②는 영속성 컨텍스트 **안에 들어가는 객체**예요. 동일성을 지키려고
  - 1차 캐시에 진짜 엔티티가 이미 있으면 → `getReferenceById()`도 **진짜**를 반환
  - 프록시가 먼저 들어가 있으면 → `find()`도 **프록시**를 반환

## 다음에 이어볼 것

- 준영속 상태: 트랜잭션이 끝난 뒤 받은 엔티티에 `setName()`하면? (12-08에 내고 못 푼 Q4)
- 지연 로딩과 N+1, fetch join
- OSIV
