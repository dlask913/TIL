## (spring) 데이터 검증 및 애플리케이션 기능 추가
> Bean Validation 애노테이션, `@Valid` 와 `@Validated` 의 동작 방식, 표준 애노테이션으로 검증할 수 없는 조건 처리, 조회와 변경 기능, `save()` 를 호출하는 이유, ID 생성 방식

<br>

## 요청 데이터 검증
- 서비스 계층에 검증 로직을 넣으면 같은 코드가 반복되기 때문에, 요청 데이터를 담는 record 자체에 검증 조건을 선언하는 것이 좋다
- 길이 제한, null 확인처럼 공통으로 쓰이는 검증은 자바 표준인 Bean Validation 으로 정의되어 있다
  - JSR-303 으로 시작했으며 현재 이름은 Jakarta Validation 이다

#### 의존성 추가
```kotlin
implementation("org.springframework.boot:spring-boot-starter-validation")
```

#### 검증 애노테이션 적용
```java
public record MemberRegisterRequest(
        @Email String email,
        @Size(min = 5, max = 20) String nickname,
        @Size(min = 8, max = 100) String password) {
}
```
- `@Email`, `@Size` 는 값이 null 이면 검증을 통과시킨다 (`@Email` 은 빈 문자열도 통과) → null 값은 별도 체크해야 한다 (`@NotNull` 이나 `@NotBlank` 등)

| 애노테이션 | null | 빈 문자열 `""` | 공백 `" "` |
|---|---|---|---|
| `@NotNull` | 막음 | 통과 | 통과 |
| `@NotEmpty` | 막음 | 막음 | 통과 |
| `@NotBlank` | 막음 | 막음 | 막음 |

<br>

### 서비스 계층에서 검증하기
- 애노테이션은 검증 조건을 선언할 뿐이므로, 검증을 실행하도록 `@Validated` 와 `@Valid` 를 적용해야 한다

| | `@Validated` | `@Valid` |
|---|---|---|
| **제공** | Spring | 자바 표준 (Jakarta Validation) |
| **위치** | 구현 클래스 (`MemberService`) | 인터페이스의 메서드 파라미터 |
| **역할** | 이 클래스의 메서드가 호출될 때 검증을 실행한다 | 파라미터 객체의 내부 필드까지 검증한다 |

```java
public interface MemberRegister {
    Member register(@Valid MemberRegisterRequest registerRequest);
}

@Validated
public class MemberService implements MemberRegister {
    @Override
    public Member register(MemberRegisterRequest registerRequest) {
        // 유효성 검증을 통과한 요청만 여기까지 들어온다
        checkDuplicateEmail(registerRequest);
        // ...
    }
}
```

#### 동작 방식
```
호출하는 쪽 (컨트롤러, 테스트)
   ↓ register(request)
[프록시]  @Valid 파라미터 검증 ── 실패 → ConstraintViolationException
   ↓ 통과
[MemberService]  register() 실행
```
- 스프링이 `@Validated` 가 붙은 빈을 프록시로 감싸고 메서드가 실행되기 전에 파라미터를 검증한다
- 프록시를 거쳐야 검증되므로 다음의 경우에는 검증이 실행되지 않는다
  - 단위 테스트처럼 `new MemberService(..)` 로 직접 생성한 경우 → 검증은 `@SpringBootTest` 같은 통합 테스트로 확인한다
  - 같은 클래스 안에서 자신의 메서드를 호출한 경우
- 호출하는 쪽은 인터페이스만 보고 사용하므로, `@Valid` 는 인터페이스에 선언한다

<br>

### 표준 애노테이션으로 검증할 수 없는 조건의 경우
#### 1. 여러 곳에서 사용한다면 커스텀 애노테이션을 만든다
- 애노테이션과 검증 로직(`ConstraintValidator`)을 구현하면 표준 애노테이션처럼 사용할 수 있다
```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = NoSpaceValidator.class)
public @interface NoSpace {
    String message() default "공백을 포함할 수 없습니다";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class NoSpaceValidator implements ConstraintValidator<NoSpace, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || !value.contains(" ");
    }
}
```

#### 2. 한두 군데에서만 사용한다면 DTO 의 생성자에서 검증한다
- 생성자의 검증은 객체를 생성할 때 실행되므로, `@Valid` 검증보다 먼저 실행된다
```java
public record MemberRegisterRequest(
        @Email String email,
        @Size(min = 5, max = 20) String nickname,
        @Size(min = 8, max = 100) String password) {

    public MemberRegisterRequest {
        if (nickname != null && nickname.contains(" ")) {
            throw new IllegalArgumentException("닉네임은 공백을 포함할 수 없습니다: " + nickname);
        }
    }
}
```

<br>

## 회원 애플리케이션 기능 추가
### 조회와 변경 기능 분리하기
- 회원 기능을 제공하는 인터페이스(provided port)를 조회용(`MemberFinder`)과 변경용(`MemberRegister`)으로 분리한다
- 사용하는 쪽은 필요한 기능만 의존하면 된다 (인터페이스 분리 원칙, ISP)

```java
// 조회
public interface MemberFinder {
    Member find(Long memberId);
}

// 변경
public interface MemberRegister {
    Member register(@Valid MemberRegisterRequest registerRequest);
    Member activate(Long memberId);
}
```

<br>

### 회원 조회와 예외 처리
- 조회 결과가 없을 수 있는 메서드는 반환 타입을 `Optional` 로 선언한다
- `orElseThrow()` 에 람다를 넘기면 회원이 없을 때만 실행된다 → 회원이 있으면 메시지 문자열과 예외 객체를 만들지 않으므로 불필요한 작업을 줄일 수 있다

```java
Member member = memberRepository.findById(memberId)
    .orElseThrow(() -> new IllegalArgumentException("회원을 찾을 수 없습니다. id: " + memberId));
```

<br>

### 수정할 때도 save() 를 호출한다
- JPA 는 트랜잭션 안에서 영속 상태인 엔티티가 변경되면 `save()` 를 호출하지 않아도 DB 에 반영한다 (변경 감지)
- 그래도 Spring Data 의 Repository 를 사용할 때는 `save()` 를 명시적으로 호출하는 것이 좋다

```java
@Override
public Member activate(Long memberId) {
    Member member = memberRepository.findById(memberId)
        .orElseThrow(() -> new IllegalArgumentException("회원을 찾을 수 없습니다. id: " + memberId));

    member.activate();

    return memberRepository.save(member); // 데이터 변경 후 저장
}
```

#### 이유1. Repository 추상화와의 일관성
- Spring Data 는 JPA 뿐 아니라 여러 저장 기술을 같은 방식으로 다루도록 Repository 를 제공한다
- 변경 감지는 JPA 의 특성이므로, 이에 의존하지 않고 공통된 방식(save)을 따른다
- [공식 문서](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)도 JPA 에서는 필수가 아니지만, Repository 추상화와의 일관성을 위해 호출하도록 안내한다

#### 이유2. 도메인 이벤트 발행
- `save()` 를 호출해야 엔티티에 등록된 도메인 이벤트가 발행된다 (Domain Event Publication)
- 도메인 이벤트: 도메인에서 일어난 중요한 사건 (ex> 회원이 등록되었다, 회원이 활성화되었다)
- 엔티티가 이벤트를 모아 두면(`@DomainEvents`) Spring Data 가 `save()`, `delete()` 등이 호출될 때 발행한다
- 이벤트를 받는 쪽에서 메일 발송 같은 후속 작업을 처리하면, 서비스가 후속 작업을 직접 알 필요가 없다

<br>

### 회원 조회 테스트하기
- 등록과 조회가 같은 트랜잭션에서 실행되므로, 그대로 조회하면 1차 캐시에 있는 객체가 반환된다
- 실제로 DB 에서 조회하는지 확인하려면 영속성 컨텍스트를 비워야 한다
  - `flush()` 로 변경 내용을 DB 에 반영한 뒤 `clear()` 로 1차 캐시를 비운다
  - `flush()` 없이 `clear()` 를 하면 아직 반영되지 않은 변경이 사라진다. INSERT 가 언제 실행되는지는 ID 생성 방식에 따라 다르다
```java
@Test
void find() {
    Member member = memberRegister.register(MemberFixture.createMemberRegisterRequest());
    entityManager.flush();
    entityManager.clear();

    Member found = memberFinder.find(member.getId());

    assertThat(found.getId()).isEqualTo(member.getId());
}
```

#### ID 생성 방식에 따른 차이 (IDENTITY, SEQUENCE)
- 영속성 컨텍스트에서 엔티티를 관리하려면 ID 가 필요하므로, ID 를 얻는 방법에 따라 INSERT 시점이 달라진다

| | IDENTITY | SEQUENCE |
|---|---|---|
| **ID 를 얻는 방법** | INSERT 를 실행하면 DB 가 생성한다 | DB 의 시퀀스에서 번호를 먼저 받아 온다 |
| **INSERT 시점** | save() 를 호출할 때 바로 | flush 할 때 |
| **INSERT 배치 처리** | 불가능 | 가능 |
| **지원 DB** | MySQL, PostgreSQL, H2 등 | PostgreSQL, Oracle, H2 등 (MySQL 은 미지원) |

```java
// IDENTITY
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// SEQUENCE
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE)
private Long id;
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) <br>
[Spring Boot - Validation](https://docs.spring.io/spring-boot/reference/io/validation.html) <br>
[Spring Framework - Java Bean Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html) <br>
[Hibernate Validator Reference Guide](https://docs.hibernate.org/stable/validator/reference/en-US/html_single/)<br>
[Spring Data JPA - Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) <br>
[Spring Data JPA - Publishing Events from Aggregate Roots](https://docs.spring.io/spring-data/jpa/reference/repositories/core-domain-events.html)
