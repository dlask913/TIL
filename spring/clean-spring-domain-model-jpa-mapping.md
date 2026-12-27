## (spring) 도메인 모델 JPA 매핑하기
> 엔티티 식별자, 기본 생성자, 값 객체와 Enum 매핑, 자연 키, 테스트 픽스처

<br>

## JPA 엔티티 매핑
- `@Entity`, `@Id`, `@Embedded` 같은 애노테이션은 매핑 정보를 담은 메타데이터이며, 도메인 로직의 동작을 바꾸지 않는다

### 엔티티 식별자
- 고유성: 두 개의 엔티티가 같은 식별자 값을 가지면 안 된다 
- 불변성: 한 번 값이 할당되면 엔티티의 생명주기 동안 절대 변경되면 안 된다 
- 업무적인 의미가 있는 값에 묶이지 않게 분리해 두는 편이 낫다 (디커플링)
- DB 에서 primary key, 비즈니스적인 의미를 가진 자연 키보다는 인조 키(대리 키)를 사용한다 
  - ex> 일련번호(MySQL 의 Auto Increment 기능 사용), UUID 

<br>

### 엔티티의 기본 생성자는 protected 로 둔다
- JPA 엔티티에는 public 또는 protected 기본 생성자가 필요하다
- JPA 가 조회 결과로 객체를 만들고 지연 로딩용 프록시가 엔티티를 상속하기 때문이다
- 정적 팩토리 메서드를 거치도록 protected 로 제한한다 → @NoArgsConstructor(access = AccessLevel.PROTECTED)
```java
@Entity @Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Member {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    ...
}
```

<br>

### 값 객체 매핑하기 (@Embedded, @Embeddable)
- 엔티티의 필드가 값 객체인 경우 `@Embedded` 와 `@Embeddable` 을 사용한다
- 별도 테이블을 만들지 않고 엔티티 테이블의 컬럼으로 저장된다

```java
@Entity
public class Member {
    @Embedded
    private Email email;
}

@Embeddable
public record Email(String address) { ... }
```

#### record 를 @Embeddable 로 사용해도 될까?
- JPA 3.1 까지는 임베더블 클래스에 기본 생성자가 필요해, 기본 생성자가 없는 record 는 표준에 맞지 않았다
- Hibernate 는 6.2 부터 record 를 지원했고, JPA 3.2 부터는 표준에도 포함되었다
- 따라서 JPA 3.2 이상을 사용하는 Spring Boot 4 에서는 record 를 그대로 사용하면 된다
- 단, `@Entity`는 record 로 만들 수 없다

<br>

### Enum 매핑하기 (@Enumerated)
- enum 타입의 필드는 `@Enumerated(EnumType.STRING)` 으로 매핑한다
- 기본값인 ORDINAL 은 순서를 숫자로 저장해, 상수의 순서가 바뀌면 기존 데이터의 의미가 달라진다

```java
@Entity
public class Member {
    @Enumerated(EnumType.STRING)
    private MemberStatus status;
}

public enum MemberStatus {
    PENDING, ACTIVE, DEACTIVATED
}
```

<br>

## 엔티티의 자연 키 지정
- Member 엔티티에서 email은 유니크해야하는 비즈니스적 식별자이므로 제약조건이 필요하다 
- `@NaturalId`를 사용하면 유니크 제약과 함께 비즈니스 식별자임을 나타내며, 자연 키로 조회할 때도 캐시를 활용할 수 있다
  - Hibernate가 자연 키 → 기본 키 매핑을 기억해서 같은 영속성 컨텍스트에서는 쿼리를 다시 실행하지 않는다
  - `session.find(Member.class, email, KeyType.NATURAL)` 로 조회할 때만 적용된다
  - 기본적으로 값을 변경할 수 없으며, 변경을 허용하려면 mutable = true 로 설정한다
- `unique=true` 조건은 DB에 유니크 제약만 건다
```java
// unique
@Column(unique = true)
private String nickname;

// @NaturalId
@NaturalId
@Embedded
private Email email;
```
- `@NaturalId`와 `@NaturalIdCache`를 같이 사용하면 자연 키 → 기본 키 매핑을 2차 캐시에도 저장해 다른 트랜잭션에서도 재사용한다
  - 별도의 2차 캐시 설정이 필요하고, 엔티티 자체는 저장하지 않으므로 엔티티까지 캐시하려면 `@Cache` 를 함께 사용한다
```
[Spring Boot 앱의 메모리]
 ├── 1차 캐시(영속성 컨텍스트): 트랜잭션마다 하나씩, 끝나면 사라짐
 │     ├── 요청 A 전용
 │     └── 요청 B 전용
 └── 2차 캐시(EntityManagerFactory): 앱에 하나, 모든 요청이 함께 사용
          ↓ 여기에도 없으면
        [DB]
```

<br>

## Test Fixture로 중복 제거하기
- 테스트 픽스처: 테스트를 실행하기 위해 미리 준비하는 객체나 데이터
- 여러 테스트에서 반복되는 준비 코드를 `MemberFixture` 에 모아 두고 가져다 쓴다
- 검증에 중요한 값(ex> 잘못된 이메일)은 파라미터로 받아 테스트 코드에 드러나게 한다

```java
// src/test/java/tobyspring/splearn/domain/MemberFixture.java
public class MemberFixture {
    public static MemberRegisterRequest createMemberRegisterRequest(String email) {
        return new MemberRegisterRequest(email, "toby", "secret");
    }

    public static MemberRegisterRequest createMemberRegisterRequest() {
        return createMemberRegisterRequest("toby@splearn.app");
    }

    public static PasswordEncoder createPasswordEncoder() {
        return new PasswordEncoder() {
            @Override
            public String encode(String password) {
                return password.toUpperCase();
            }

            @Override
            public boolean matches(String password, String passwordHash) {
                return encode(password).equals(passwordHash);
            }
        };
    }
}
```

```java
// 변경 전: 테스트마다 준비 코드가 반복된다
var request = new MemberRegisterRequest("toby@splearn.app", "toby", "secret");
var passwordEncoder = new PasswordEncoder() { ... };
Member member = Member.register(request, passwordEncoder);

// 변경 후
class MemberTest {
    Member member;
    PasswordEncoder passwordEncoder;

    @BeforeEach
    void setUp() {
        passwordEncoder = createPasswordEncoder();
        member = Member.register(createMemberRegisterRequest(), passwordEncoder);
    }

    @Test
    void registerMember() {
        assertThat(member.getStatus()).isEqualTo(MemberStatus.PENDING);
    }

    @Test
    void invalidEmail() {
        assertThatThrownBy(() ->
            Member.register(createMemberRegisterRequest("invalid email"), passwordEncoder)
        ).isInstanceOf(IllegalArgumentException.class);
    }
}
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) <br>
[Jakarta Persistence 3.2 - New features](https://jakarta.ee/specifications/persistence/3.2/) <br>
[Hibernate ORM 6.2 릴리스](https://hibernate.org/orm/releases/6.2/)
