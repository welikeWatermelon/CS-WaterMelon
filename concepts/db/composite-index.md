# 복합 인덱스와 컬럼 순서

여러 컬럼을 묶은 인덱스예요. 핵심은 **어떤 순서로 정렬돼 있느냐**예요.

## 1. 정렬 구조

`INDEX (a, b)`는 **a로 먼저 정렬하고, a가 같은 것끼리만 b로 정렬**해요. 전화번호부의 "성 → 이름"과 같아요.

```
(a, b)
(1, 3)
(1, 7)
(2, 1)
(2, 5)
(3, 2)
```

- a는 전체가 정렬돼 있어요.
- b는 a 구간 안에서만 정렬돼 있고, 전체로 보면 3, 7, 1, 5, 2처럼 흩어져 있어요.

## 2. 왼쪽 접두사 규칙 (Leftmost Prefix Rule)

왼쪽 컬럼부터 **연속으로** 써야 인덱스로 탐색할 수 있어요.

| 조건 (`INDEX (a, b)`) | 활용 |
|---|---|
| `a = 1` | ✅ a로 탐색 |
| `a = 1 AND b = 5` | ✅ a, b 둘 다로 범위 좁힘 |
| `a = 1 AND b > 5` | ✅ a가 하나로 고정되면 그 안에서 b가 정렬돼 있음 |
| `a > 1 AND b = 5` | 🔺 a까지만 탐색, b는 필터 |
| `b = 5` | ❌ 첫 컬럼이 없어 시작 위치를 못 찾음 |

`INDEX (a, b, c)`에서 `a = 1 AND c = 3`이면 b가 비어서 a까지만 탐색하고 c는 필터예요.

> 한 줄로: **범위 조건이 나오거나 중간 컬럼이 비면, 그 뒤 컬럼은 탐색에 못 쓴다.**

### 탐색 vs 필터 (ICP)

MySQL 5.6+의 **ICP(Index Condition Pushdown)**는 탐색에 못 쓰는 뒤쪽 조건을 인덱스 단계에서 먼저 걸러줘요. 범위를 좁히진 못해도 테이블까지 가는 횟수(랜덤 I/O)는 줄어요. EXPLAIN Extra에 `Using index condition`으로 보여요.

## 3. 컬럼 순서 정하기

1. **`=` 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에**
   - `WHERE status = 'ON_SALE' AND created_at > ?` → `(status, created_at)`
   - 반대로 `(created_at, status)`면 created_at이 범위라 status는 필터만 돼요.
2. 둘 다 `=`라면 그때 카디널리티(값 종류 수)가 높은 컬럼을 앞에 두는 걸 고민해요.
3. 여러 쿼리를 인덱스 하나로 커버해야 하면, 더 자주·더 무거운 쿼리를 기준으로 골라요.

## 4. 정렬(ORDER BY)까지 해결

```sql
SELECT * FROM product
WHERE status = 'ON_SALE'
ORDER BY created_at DESC
LIMIT 20;
```

인덱스 `(status, created_at)`이면:

- status 구간 안은 이미 created_at 순이라 **거꾸로 읽으면 DESC**
- `LIMIT 20`이면 **20개만 읽고 멈춤**
- 인덱스가 없으면 조건에 맞는 행을 전부 읽고 정렬(**filesort**)한 뒤 20개만 써요. 정렬은 CPU와 sort_buffer 메모리를 쓰고, 넘치면 디스크 임시 파일까지 써요.

EXPLAIN Extra에 `Using filesort`가 없으면 인덱스로 정렬을 해결한 거예요.

⚠️ 쿼리의 `ORDER BY`는 그대로 써야 해요. 실행계획이 바뀌면 순서 보장이 없어요. 줄어드는 건 DB의 정렬 작업이에요.

## 5. 설계 예시

```sql
① WHERE user_id = ? ORDER BY ordered_at DESC LIMIT 10
② WHERE user_id = ? AND status = ?
```

| 인덱스 | ① | ② |
|---|---|---|
| `(user_id, ordered_at)` | ✅ 탐색 + 정렬 생략 | user_id 탐색 + status 필터 (사용자별 행이 적어 충분) |
| `(user_id, status, ordered_at)` | 🔺 status가 비어 filesort | ✅ 둘 다 탐색 |

## 6. 주의

- 인덱스가 늘수록 **쓰기(INSERT·UPDATE·DELETE)는 느려져요.** 매번 인덱스 B+Tree도 고쳐야 하니까요.
- `(a, b)`가 있으면 `(a)` 단독 인덱스는 보통 필요 없어요 (중복).
