## (redis) Redis 주요 데이터 타입
> List, Set, Hash, Sorted Set, 키 관리, 영속성, Pub/Sub

<br>

### 1. Redis List — 큐, 스택과 블로킹 처리

```ts
LRANGE key start stop // substring 같은거같은데 음수도 지원
```

- LRANGE 는 전체 리스트를 조회하거나 양 끝 작은 범위 조회할 때 사용
- 처음이나 끝 조회하는 건 빠른데 중간부터 조회하는 건 좀 성능 우려가 있을 수 있다  -> 리스트 말고 다른 자료 구조 선택 ?

```ts
LLEN key // 시간복잡도 1
LINDEX key index // 시간복잡도 O(N), 음수도 지원
```

- Queue 로 활용할 때 RPUSH+LPOP, LPUSH+RPOP O(1)
- Stack 로 활용할 때 LPUSH +LPOP, RPUSH+RPOP 
- BLPOP, BRPOP : 블로킹 버전의 POP, List 가 비어있을 때 즉시 nil 을 반환하는 게 아니라 요소가 추가될 때까지 대기 -> BLPOP queue timeout .. 
```ts
// BLPOP <queue> <timeout> -> producer, consumer 구현할 때 활용 가능
BLPOP queue1 queue2 0 // -> 우선 순위가 있으면 여러 개 설정, 0 으로 설정하면 무한 대기
```

- BLPOP 은 커넥션을 점유하여 응답 대기 중인 상태이므로 해당 커넥션을 통해서는 응답을 받기 전까지 다른 어떤 Redis 명령도 전송할 수 없다. 
- 그래서 다른 client 를 사용하던가 커넥션 풀을 사용하던가 하는데 만약 5개짜리 풀을 생성했을 때 blpop 를 5번 실행하면 풀 안의 커넥션 5개 전부 대기 상태로 묶여버린다
```ts
const client = createRedisClient();

await client.del('async_queue');
setTimeout(async () => {
  await client.rpush('async_queue', 'async_task1');
  console.log('Added async_task1 to async_queue');
}, 3000)

const producerClient = createRedisClient();

const result = await producerClient.blpop('async_queue', 5); // 블로킹 대기 5초
if (result) {
  console.log('BLPOP Result:', result);
} else {
  console.log('BLPOP timed out without receiving any item.');
}

disconnectRedisClient(producerClient);
```

### 2. Redis Set - 중복 없는 집합
> 중복되지 않는 문자열들의 집합, 순서 없음

```
intset : 모든 요소가 정수이고 요소의 개수가 적을 때, 메모리효율적
hashtable : 요소가 많거나 정수가 아닌 값이 포함될 때, 평균 O(1) 로 검색 삭제 조회 가능
```
- SMEMBERS 는 전체 배열을 반환하는데 O(N) 이라서 싱글스레드에게 치명적일 수 있음 -> SCAN ?
- 집합 연산 거의 사용 안함 
- 중복을 허용 안하기 때문에 게시글 좋아요 시스템에서 게시글을 key 로 아래와 같이 user 를 카운트 할 수 있음
```ts
await client.sadd('post:1:likes', 'user1', 'user2', 'user3');
const likesCount = await client.scard('post:1:likes');
console.log('Number of likes for post 1:', likesCount);

const hasUser2Liked = await client.sismember('post:1:likes', 'user2');
console.log('Has user2 liked post 1?', hasUser2Liked === 1 ? 'Yes' : 'No');

await client.srem('post:1:likes', 'user2');
const likesCountAfterUnlike = await client.scard('post:1:likes');
console.log('Number of likes for post 1 after user2 unliked:', likesCountAfterUnlike);
```

### 3. Redis Hash - String 보다 메모리 효율적일 수 있음
- List 와 Set 보다 사용 빈도수가 적음
- Field-Value 쌍 저장, 객체 표현에 최적화, 필드별 개별 접근을 통해 부분 업데이트 가능
- 메모리 효율적!!! key 하나에 여러 값을 저장할 수 있기 때문인듯
```
listpack : Redis 7.0 이전에는 ziplist
1. Hash 필드 개수가 hash-max-listpack-entries 보다 작거나 같고 (512)
2. 모든 필드 이름과 값의 크기가 hash-max-listpack-value (64) 보다 작다

-> 위 두 조건 중 하나라도 벗어나면 hashtable 로 인코딩
```
- HGET 10번과 HMGET 1번, 당연히 HMGET 한 번이 더 빠름. 네트워크 왕복 횟수를 줄일 수 있기 때문 (클라이언트와 레디스 사이의 RTT)
- HINCRBY 역시 원자적 연산
```
HINCRBY : HINCRBY key field increment
  -> key : hash 이름, field : 필드 이름, increment : 증가시킬 값
  -> HINCRBY user:1000 age 1
```

### 4. Redis Sorted Set - 점수, 순위 기반 조회
- 점수(Score) 기반 자동 정렬, 중복 없음, O(log N), 범위 조회 지원
- 두 가지 인코딩 방식 지원 : listpack 과 skiplist+hashtable
- 메모리 자체는 더 많이 사용하나 다양한 작업을 효율적으로 수행하기 위해 사용
- 스코어 기반의 데이터 조회는 skiplist 사용하고 멤버 기반의 조회는 hashtable 을 사용한다.. 로 이해, 자세히 알 필요는 없음
#### 명령어.. 
```
1. NX : ZADD leaderboard NX 100 Alice (SETNX)
2. XX : ZADD leaderboard XX 150 Bob (SETXX)
   ..
```

<br>

### Keys 관리 기법 [Redis 공식 문서에서 KEYS 는 사용하지 말라는데]
- 전체 키 한번에 조회하기 때문에 조회하는 동안 서버 블로킹 
- KEYS 운영에서 사용 X 개발이나 로컬에서나 사용, 공식문서에도 나와있음
- 대신에 SCAN 사용
```ts
SCAN cursor [pattern] [count] [type]
```
- EXISTS 사용 N(1)
```ts
EXISTS key [key ...]
```

<br>

### Redis의 데이터 영속성을 위한 3가지 패턴
- 메모리에 데이터가 적재되기 때문에 서버 재시작하면 데이터 날라감
- 영속성 설정을 하면 디스크에 저장해두고 복구할 수 있음 
#### 1. RDB 스냅샷
- Binary 형태로 저장, 파일 크기가 작고 로드가 빠름
- 백그라운드로 동작하기 때문에 redis 사용중에도 가능 (fork 사용, Copy-on-Write)
- 주기적으로 조건 만족 시 자동 저장 save 설정 -> 데이터 손실 가능성 (스냅샷 사이 변경 사항)
#### 2. AOF 로그
- Append Only File ?, 텍스트로 저장
- 어떤 명령들이 실행되었는지를 저장, 트랜잭션 로그인듯? (DML 에 대한 변경 작업 저장)
```
appendfsync always : 명령마다 동기화
appendfsync everysec : 1초마다 동기화 (권장 설정)
appendfsync no : OS 에 맡김, 최대 성능, Linux 는 30초?
BGREWRITEAOF : 파일 압축
```
#### 3. Hybrid 방식
- 앞부분은 RDS 스냅샷 + 뒷부분은 AOF 로그
- 빠른 로딩 + 최소 데이터 손실 -> 최적의 복구 성능
- RDB 스냅샷 로드 하고 AOF 로 명령어 수행하여? 복구

<br>

### Redis Pub/Sub — 실시간 이벤트 전달
- Redis Pub Sub 은 유실이 허용되는 가벼운 이벤트에서만 사용
- 유실이 되면 안되는 환경에서는 고려 대상 아님
- 주요 기능 
```
SUBSCRIBE : 일반 구독 
PSUBSCRIBE : 패턴 구독
PUBLISH : 메시지 발행(실시간)
```
- Fire and Forgot? 
- 메시지 전달 보장 수준 : 메시지를 중간에 저장하는 횟수
```
At-Most-Once 최대1번 - Redis Pub/Sub 0번 또는 1번
At-Least-Once 최소1번 - RabbitMQ ACK 1번 이상
Exactly-Once 정확히 1번 - Kafka Transactions 정확히 1번
```

<br>

## 참고
[인프런 - 초당 500,000+건 트래픽을 처리하는 카카오 면접관의 Redis](https://inf.run/aWM2v)
