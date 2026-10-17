## (redis) Redis 입문 및 기본 자료구조
> Redis의 다양한 Cluster 환경 설계기법, Redis 사용 패턴의 80%는 String 타입을 활용한다

<br>

### Redis의 다양한 Cluster 환경 설계기법
#### Master-Replica : 데이터 복제와 읽기 부하 분산
- 하나의 Master 에 여러개의 Replica 를 연결하여 데이터를 복제하는 구성
- Master 는 쓰기(변경) 요청 처리, 데이터 변경 내용을 Replica 에 전달한다
- Replica 는 기본적으로 쓰기 작업 수행할 수 없고 읽기 요청을 처리하여 Master 의 읽기 부하를 분산
- Master 가 다운되면 수동으로 Replica 중 하나를 승격시켜 Master 로 올릴 수 있음 -> downtime 발생 -> 이러한 장애 대응을 자동화하기위해 Sentinel 사용

#### Sentinel : 모니터링과 자동 장애 조치
- Sentinel 은 Redis 와 별도의 독립적인 프로세스로 Master 와 Replica 의 상태를 감시한다
- ping 을 날려 health check, 자동 failover (Master 다운되면 알아서 Replica 중 하나를 master 로 승격시킴)
- Sentinel 은 하나만 있으면 SPOF 가 되기 때문에 최소 3개로 설계하는 것이 권장된다 
- 여러개의 Sentinel 이 과반수 이상 S다운이라고 판단하면 O다운이 되어 Master 에 문제가 있다 판단

#### Redis Cluster : 샤딩과 장애 조치
- 샤딩은 데이터를 여러 노드에 분산하여 저장하는 기법
- Redis Cluster 는 Hash Slot 을 이용해 데이터를 여러 Master 에 분산한다 (총 16384개)
```
Master 1: 슬롯     0 ~  5460
Master 2: 슬롯  5461 ~ 10922
Master 3: 슬롯 10923 ~ 16383
```
- Master 의 Node 들은 Gossip 방식으로 서로의 정보를 주고받는다
- 각 Master 에 Replica 를 연결하면 장애 시 Replica 를 승격하는 자체 장애 조치 기능을 사용할 수 있으므로 Sentinel 이 필요하지 않다
- 같은 슬롯 내 데이터까지만 같이 조회가 가능함 한 번의 여러 슬롯의 데이터를 모두 조회하려고 하면 에러가 발생한다 -> 해시태그 기법을 사용하면 됨, 키 이름에 중괄호 사용

<br>

### Redis 사용 패턴의 80%는 String 타입을 활용한다
- Key 는 다 String 이고 value 도 대부분 String 을 사용한다 (Binary Safe)
- Redis는 C로 구현되어 있으며, 문자열을 효율적으로 관리하기 위해 **SDS(Simple Dynamic String)**라는 자료구조를 사용한다.
#### Binary Safe이란? 
- 이미지, 압축 파일, 암호화 데이터 등 어떤 형태의 Binary 데이터가 들어와도 데이터가 잘리거나 변형되지 않고 원본 그대로 처리할 수 있는 성질
- 기존 C 언어 방식은 문자열의 끝을 나타내기 위해 null 바이트(\0)를 사용 -> 문자열 중간에 null 바이트가 있으면 그 문자가 끝난 것으로 인식 -> 이미지, 이진 데이터의 경우에 중간에 null 바이트가 있으면 잘림

#### 1. 최대 크기는 512MB -> 5억 3천만글자
- 근데 작은 값으로 쪼개 관리하는 것이 좋음(m~KB) -> 네트워크 비용 때문에

#### 2. SDS : len, free, buf -> 버퍼 오버플로우 방지, 바이너리 세이프, 효율적 Append
- 3가지 인코딩 방식 : int 인코딩, embstr 인코딩 (44바이트 이하, 연속 메모리 할당) - 읽기 전용, raw 인코딩(44바이트 초과, 분리 메모리 할당) - 수정 가능
- 인코딩 방식에 따라 메모리 효율이 다르다
```
- int : Redis 객체 헤더(16바이트) + 정수값(8바이트) = 약 24바이트
- embstr : Redis 객체와 SDS 를 합쳐서 약 20바이트 + 문자열 길이
- raw : Redis 객체(16바이트) + SDS 헤더(8바이트) + 문자열 길이 + 여유 공간
  
ex> "hello" (5바이트) 를 embstr 로 저장하면 25바이트, raw 로 저장하면 30바이트
```

#### 3. 명령어 
- `SET` : 키에 값 저장 
```
SET users:1000:name 김철수
```
- `GET` : 키 값 조회, 값이 없으면 nil 반환, String 타입만 조회 가능
- `INCR` 및 `DECR` : 원자적 연산을 통한 동시성 보장, Race Condition 방지 (기존에 키가 없는 경우에는 미리 0으로 초기화하고 1 증가 연산)
```
INCRBY users:1000:visits 5
```
- `MSET`, `MGET` : 여러 키-값을 한 번에 저장(원자적 실행)하고 한 번에 조회 -> 네트워크 RTT 감소, Redis 처리 시간이 짧더라도 한 번에 하나씩 값을 저장하게 되면 네트워크 왕복 시간이 쌓일 수 있음 -> 성능 향상
- Redis 는 기본적으로 단일 스레드이기 때문에 MSET 을 처리하는 동안 다른 작업들은 대기를 해야 함, 그래서 한 번에 너무 많은 개수를 처리하지 말고 나눠서 처리 권장(10~100개)
```
MSET users:1000:name "김철수" users:1000:email "hong@test.com"
MGET users:1000:name users:1000:age
```
- 파이프라이닝은 서로 다른 명령을 순차적으로 한 번에 보낼 수 있는데 원자적 실행을 보장하지 않음 
- `SETEX` : TTL 함께 설정 (캐싱), 근데 그냥 SET 으로 사용하면 됨. 현재는 SETEX 로 잘 사용 안함
```
SETEX sessions:abcd1234 3600 "session_data"
```
- `SETNX(Set if Not eXists)` - 키가 없을 때만 저장, 중복 방지.. 분산 락 구현할 때 사용.. 여러 서버가 한 번에 같은 작업을 요청했을 때 SETNX 가 성공한 서버에서만 작업 진행 

<br>

### Redis Test 를 위한 환경 구축 및 String
- nodejs msi 다운받아서 관리자로 실행해서 설치 완료 
- 설치 후에 npm 명령어 실행에 실패한다면 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` 입력 
```powershell
PS C:\Users\USER\Desktop\lecture-redis> npm -v
npm : 이 시스템에서 스크립트를 실행할 수 없으므로 C:\Program Files\nodejs\npm.ps1 파일을 로드할 수 없습니다. 자세한 내용은 about_Execution_Policies(https://go.microsoft.com/fwlink/?LinkID=135170)를 참조하
십시오.
위치 줄:1 문자:1
+ npm -v
+ ~~~
    + CategoryInfo          : 보안 오류: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess

PS C:\Users\USER\Desktop\lecture-redis> Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
PS C:\Users\USER\Desktop\lecture-redis> npm -v
11.19.0
```

<br>

## 참고
[인프런 - 초당 500,000+건 트래픽을 처리하는 카카오 면접관의 Redis](https://inf.run/aWM2v)

<br>

> ※ 공식문서
> [Redis](https://redis.io/)
> [Redis Insight](https://redis.io/insight/)
> [Redis Gate Korea](https://redisgate.kr/redis/command/zsets.php)
> [Redis Cloud](https://redis.io/ko/redis-enterprise-cloud/)
