# 캐시 전략

## 한 줄 요약

자주 읽는 데이터를 빠른 저장소(메모리)에 두어 DB 부하와 응답 시간을 줄이는 방법이에요. 읽기·쓰기 전략, 무효화, 장애 패턴(스탬피드·애벌런치)을 같이 알아야 해요.

## 읽기 전략: Cache-Aside (Lazy Loading)

애플리케이션이 캐시와 DB를 **직접** 오가요.

- 읽기: 캐시 조회 → hit이면 반환 / miss면 DB 조회 → 캐시에 저장 → 반환
- 수정: DB 수정 → 해당 캐시 **삭제** (다음 읽기에서 miss로 최신 값이 채워짐)

갱신(set) 대신 삭제를 쓰는 이유는 두 가지예요.
- 동시 수정 시 캐시 set 순서가 뒤바뀌어 오래된 값이 남는 경합을 피해요.
- 수정만 되고 안 읽히는 데이터를 미리 캐시에 올리는 낭비를 막아요.

> Read-Through/Write-Through는 캐시가 DB 앞에서 대신 읽고 쓰는 구조예요. Cache-Aside에는 이런 프록시가 없어요.

## 쓰기 전략

| | Write-Through | Write-Back |
|---|---|---|
| DB에 쓰는 시점 | 캐시와 **동시에** | 캐시에만 쓰고 **나중에 모아서** |
| 장점 | 일관성·안전성 | 쓰기 빠름, DB 부하↓ |
| 단점 | 쓰기가 느림 | 반영 전 캐시가 죽으면 **유실** |
| 어울리는 데이터 | 결제, 재고 | 조회수, 좋아요 |

Write-Back 예: Redis `INCR`로 조회수를 쌓고 스케줄러가 주기적으로 DB에 반영해요.

## 캐시 장애 패턴

| | 만료되는 키 | 해결 |
|---|---|---|
| 스탬피드 (Thundering Herd) | 인기 키 **1개** | 락 + 더블 체크, 미리 갱신 |
| 애벌런치 (Avalanche) | 키 **여러 개** 동시 | TTL에 랜덤 값(jitter) 추가 |

스탬피드 락 방식의 핵심은 **락을 얻은 뒤 캐시를 다시 확인(더블 체크)** 하는 거예요. 안 하면 대기하던 요청이 순서대로 전부 DB로 가요.

```java
List<Product> cached = cache.get(key);
if (cached != null) return cached;                 // hit

if (redis.setIfAbsent(lockKey, "1", Duration.ofSeconds(5))) {   // 락 (만료시간 필수)
    try {
        cached = cache.get(key);                   // 더블 체크
        if (cached != null) return cached;
        List<Product> list = repository.find();    // DB 조회
        cache.set(key, list, Duration.ofSeconds(60));
        return list;
    } finally { redis.delete(lockKey); }
}
// 락 실패 → 잠깐 대기 후 캐시 재조회 (재시도 횟수 제한)
```

## 로컬 캐시 vs 분산 캐시

- 로컬 캐시(서버 메모리): 빠르지만 서버마다 따로라 **동기화가 안 돼요.** 한 서버에서만 무효화하면 다른 서버에 옛 값이 남아요.
- 분산 캐시(Redis): 서버들이 공유해서 정합성이 좋아요. 네트워크 비용이 있어요.
- 잘 안 바뀌는 데이터는 로컬 캐시 + 짧은 TTL, 정합성이 중요하면 분산 캐시를 써요.
