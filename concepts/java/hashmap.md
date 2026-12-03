# HashMap 내부 구조

## 한 줄 요약

`hashCode()`로 버킷을 찾고, 충돌하면 연결하고, `equals()`로 정확한 key를 확정해요.

## put 흐름

1. key의 `hashCode()` 계산 후 해시를 한 번 섞음
2. `hash & (버킷 수 - 1)`로 버킷 결정 (버킷 수는 항상 2의 거듭제곱)
3. 버킷이 비어 있으면 바로 저장
4. 노드가 있으면 `equals()`로 같은 key인지 확인. 같으면 덮어쓰고, 다르면(충돌) 같은 버킷에 연결

조회(`get`)도 같은 방식으로 버킷을 찾고 `equals()`로 key를 찾아요.

## 충돌과 트리화 (Java 8+)

- 기본은 연결 리스트(체이닝)
- 한 버킷에 노드 8개 이상(버킷 수 64 이상)이면 레드블랙 트리로 변환 → 조회 O(n)에서 O(log n)
- 6개 이하로 줄면 다시 리스트

## resize

- 데이터 수가 `버킷 수 × 0.75`(load factor)를 넘으면 버킷을 2배로 확장 (16칸이면 12개 초과 시 32칸)
- 버킷 수가 바뀌면 위치 계산 결과도 바뀌어 모든 데이터를 재배치(rehash) → O(n)
- 넣을 개수를 알면 초기 용량을 지정해서 resize를 줄여요

## equals/hashCode와의 관계

- equals는 필드 기준인데 기본 hashCode는 객체 자체 기준이라, equals만 오버라이드하면 같은 값 객체도 해시가 달라 다른 버킷으로 가서 조회 실패·중복 발생
- 버킷은 hashCode로 고르고 equals는 그 버킷 안에서만 써요. equals가 true여도 hashCode가 다르면 equals까지 가지 못해요
- 계약: equals가 true면 hashCode도 같아야 해요 ([equals-hashcode-string.md](equals-hashcode-string.md))
- key 객체의 필드를 put 이후에 바꾸면 (객체 주소는 그대로여도) 필드로 계산한 hashCode 결과가 달라져 다른 버킷을 찾아가요. key는 불변 객체가 안전해요 (value가 바뀌는 건 무관)

## 기본 hashCode와 오버라이드

- 기본 hashCode는 필드를 재료로 쓰지 않아요. HotSpot(Java 8+) 기본 설정은 난수처럼 만든 값을 객체 헤더에 저장해요
- 상속만 하면 이 기본 동작이고, 직접 재정의해야 `name` 같은 필드 기준이 돼요

| 오버라이드 | `get(new Person("kim"))` |
|---|---|
| equals만 | null (거의 항상 해시가 다름) |
| hashCode만 | null (equals가 `==` 비교) |
| 둘 다 | 값 조회 성공 |

## 동시성

- HashMap은 스레드 안전하지 않아요. 동시 put 시 값 유실·size 오류, resize 중 충돌(Java 7은 무한 루프)
- 대안은 `ConcurrentHashMap`: 빈 버킷은 CAS, 노드가 있으면 첫 노드를 잠근 채 삽입. 같은 버킷 동시 put도 순차 처리돼요
- CAS는 비교와 교체가 원자적이라 확인과 쓰기 사이에 틈이 없어요. 실패한 스레드는 다시 확인해요
- 여러 단계 연산(확인 후 put)은 `putIfAbsent`, `compute`, `merge`로 한 번에 처리해요
- `Hashtable`, `synchronizedMap`은 전체 락이라 느려요
- 순서는 원래 보장하지 않아요 (순서가 필요하면 LinkedHashMap, TreeMap)

## 면접 한 줄

"HashMap은 hashCode로 버킷을 찾고 충돌하면 리스트(8개 이상이면 트리)로 연결해서 equals로 key를 확정해요. 버킷이 75% 차면 2배로 resize해요."

## 코드 예시

```java
class Person {
    private final String name;
    Person(String name) { this.name = name; }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person)) return false;
        return Objects.equals(name, ((Person) o).name);
    }
    @Override public int hashCode() { return Objects.hash(name); }  // equals와 같은 필드
}
// p1 == p2 → false (주소 다름), p1.hashCode() == p2.hashCode() → true (name 기준)
// record Person(String name) {} 이면 equals·hashCode 자동 생성
```
