# ☕ Java — Q&A 모음

출퇴근 때 푼 문제를 날짜순으로 쌓아요. 면접 직전에 이 파일만 훑어봐도 되게끔 모범답안은 짧게 정리해요.

<!-- 새 문제는 아래에 추가 -->

### 2026-11-26 — JVM 구조
**Q. 소스가 실행되기까지 JVM은 어떤 과정을 거치나요?**
- javac로 바이트코드(.class) 생성 → 클래스 로더가 적재 → Runtime Data Area(Heap/Stack/Method Area) → 실행 엔진(인터프리터+JIT, GC)이 실행

### 2026-11-26 — Stack과 Heap
**Q. `Person p = new Person()`에서 p와 객체는 어디에 저장되나요?**
- 참조 변수 p는 Stack, 객체는 Heap. 기본형 지역변수는 값이 Stack에 저장
- 메서드 종료로 p가 사라지면 가리키는 곳이 없는 객체는 GC 대상

### 2026-11-26 — GC 판단 기준, Young/Old
**Q. GC는 안 쓰는 객체를 어떻게 판단하고, 힙을 왜 Young/Old로 나누나요?**
- GC Root(Stack 지역변수, static 변수, 스레드)에서 도달 불가능하면 회수 (static도 Root라 누수 원인이 될 수 있음)
- 대부분 객체는 금방 죽으니 Young에서 자주(Minor GC), age가 임계값을 넘은 객체는 Old로 승격해 드물게(Major GC)

### 2026-11-26 — Stop-The-World
**Q. Stop-The-World란? 왜 문제인가요?**
- GC 중 애플리케이션 스레드를 모두 멈추는 것. 요청 처리가 멈춰 지연·타임아웃 발생
- Serial/Parallel → G1(Region 분할) → ZGC(동시 처리)로 STW를 줄이는 방향으로 발전

### 2026-11-26 — GC 의심 시 확인 순서
**Q. 서버가 가끔 몇 초씩 멈추는데 GC가 원인인 것 같다면?**
- GC 로그(`-Xlog:gc*`)에서 pause 시각·Full GC 빈도·청소 후 Old 사용량 확인, jstat·모니터링, 누수면 힙 덤프(MAT)
- 대응: 힙 크기 조정, GC 변경, 누수 코드 수정

### 2026-11-26 — equals와 hashCode
**Q. `==`와 equals 차이, equals가 true면 hashCode가 같아야 하는 이유는?**
- `==` 참조 비교, equals는 오버라이드해야 값 비교
- HashMap은 hashCode로 버킷을 찾고 equals로 확인 → 계약이 깨지면 같은 값이 다른 버킷에 들어가 조회 실패·중복 발생. 같은 필드로 함께 오버라이드

### 2026-11-26 — String Pool
**Q. `"abc" == "abc"`, `"abc" == new String("abc")`는?**
- true, false. 리터럴은 String Pool 공유, new는 Heap에 새 객체. 값 비교는 equals, intern()으로 Pool 객체 획득

### 2026-11-26 — String 불변성
**Q. String은 왜 불변인가요?**
- Pool 공유(메모리 절약)가 가능하고, HashMap 키로 안전(해시 불변·캐싱), 스레드 안전, 보안(검증 후 변경 방지)

### 2026-11-27 — GC 의심 시 확인 방법 (복습)
**Q. 서버가 가끔 몇 초씩 멈출 때 GC가 원인인지 어떻게 확인하나요?**
- GC 로그(`-Xlog:gc*`)와 `jstat -gcutil`로 pause 시간, Full GC 빈도, GC 후 Old 사용량 확인
- 힙 덤프(`jmap`, MAT)는 청소해도 Old가 안 줄어 누수가 의심될 때. GC 원인 확인 단계는 아님
- 대응: G1·ZGC 같은 저지연 GC, 힙 크기 조정, 객체 생성 줄이기, 누수 수정

### 2026-12-03 — HashMap put 흐름
**Q. `map.put("apple", 1)`의 저장 위치는 어떻게 정해지나요?**
- hashCode → 해시 섞기 → `hash & (버킷 수 - 1)`로 버킷 결정. 충돌하면 연결, 조회는 equals로 key 확정

### 2026-12-03 — 충돌 쌓일 때 Java 8 개선
**Q. 한 버킷에 충돌이 쌓이면 어떻게 완화하나요?**
- 노드 8개 이상(버킷 64 이상)이면 레드블랙 트리로 변환, O(n) → O(log n). 6개 이하면 리스트로 복귀

### 2026-12-03 — resize
**Q. HashMap은 언제 resize하고 왜 비싼가요?**
- 데이터 수가 버킷 수 × 0.75를 넘으면 2배 확장. 위치 계산이 바뀌어 전체 재배치(rehash) O(n). 초기 용량 지정으로 완화

### 2026-12-03 — 가변 key
**Q. key 객체의 필드를 put 이후에 바꾸면 get이 왜 실패하나요?**
- hashCode가 달라져 다른 버킷을 조회해서 null. key는 불변 객체가 안전 (value 변경은 무관)

### 2026-12-03 — HashMap 동시성
**Q. HashMap에 여러 스레드가 동시에 put하면?**
- 값 유실·size 오류·resize 충돌(Java 7은 무한 루프). 대안은 ConcurrentHashMap(CAS + 버킷 첫 노드 락). 복합 연산은 putIfAbsent·compute·merge

### 2026-12-03 — equals만 오버라이드할 때 (복습)
**Q. equals만 오버라이드하고 hashCode를 안 하면?**
- equals는 필드(name) 기준인데 기본 hashCode는 객체 자체 기준이라 값이 같은 두 객체도 해시가 달라 다른 버킷으로 감 → equals까지 가지 못해 조회 실패·중복. 계약: equals가 true면 hashCode도 같아야 함. 해결: equals에 쓴 필드로 hashCode도 오버라이드 (`Objects.hash(name)`, record는 자동)

### 2026-12-03 — 기본 hashCode
**Q. 오버라이드하지 않은 hashCode는 무엇으로 만들어지나요?**
- 필드 내용과 무관하게 객체마다 매겨지는 값. HotSpot(Java 8+) 기본 설정은 난수 방식이고 객체 헤더에 저장됨. "주소 기반"이라고 단정하지 않기

### 2026-12-03 — CAS의 원자성
**Q. ConcurrentHashMap이 빈 버킷에 CAS를 쓰면 확인과 쓰기 사이에 끼어들 수 없나요?**
- CAS는 비교와 교체를 원자적으로 수행. 다른 스레드가 먼저 넣었으면 실패하고, 다시 확인한 뒤 첫 노드에 락을 걸고 처리


### 2026-12-04 — HashMap resize (복습)
**Q. HashMap은 언제 resize하고 왜 비싼가?**
- 데이터 수 > 버킷 수 × 0.75면 2배 확장. 위치가 바뀌어 전체 재배치 O(n). 초기 용량 지정으로 완화
