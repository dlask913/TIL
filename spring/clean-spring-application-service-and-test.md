## (spring) 애플리케이션 서비스 구현과 테스트
> 애플리케이션 서비스의 역할과 구현, Stub · Mock · Mockito 를 활용한 단위 테스트, `@SpringBootTest` 통합 테스트

<br>

## 애플리케이션 서비스 구현
- 애플리케이션 서비스는 비즈니스 로직을 직접 구현하지 않고, 도메인 모델과 포트를 순서대로 호출해 기능을 완성한다
- 기능 제공 인터페이스(provided interface) `MemberRegister`의 구현체 `MemberService` 를 구현한다
- 헥사고날 아키텍처에서는 서비스가 제공하는 기능을 인터페이스(provided port)로 정의하고 이를 구현한다
  - 어떤 한 계층이 자기 내부의 디테일을 숨기고 어떤 기능을 노출할 것인가를 인터페이스에 잘 명시한다
- 의존 객체를 `final` 로 선언하고 생성자로 주입받으면, 초기화 누락을 컴파일 시점에 알 수 있고 이후 다른 객체로 바뀌지 않는다

#### 구현 내용
- check: 도메인 객체 혼자 확인할 수 없는 조건을 검사한다 (ex> 이메일 중복)
- domain model: 도메인 모델에 비즈니스 로직 실행을 맡긴다
- repository: 변경된 도메인 모델을 저장한다
- post process: 저장 이후의 작업을 처리한다 (ex> 이메일 발송)

```java
@Service
@RequiredArgsConstructor
public class MemberService implements MemberRegister {
    private final MemberRepository memberRepository;
    private final EmailSender emailSender;
    private final PasswordEncoder passwordEncoder;

    @Override
    public Member register(MemberRegisterRequest registerRequest) {
        // check
        if(memberRepository.findByEmail(new Email(registerRequest.email())).isPresent()){
            throw new DuplicateEmailException("이미 사용중인 이메일입니다: " + registerRequest.email());
        }

        // domain model
        Member member = Member.register(registerRequest, passwordEncoder);

        // repository
        memberRepository.save(member);

        // post process
        emailSender.send(member.getEmail(), "등록을 완료해주세요", "아래 링크를 클릭해서 등록을 완료해주세요");

        return member;
    }
}
```
- 간결하게 읽힐 수 있도록 의미있는 이름으로 메서드를 추출한다 
```java
@Override
public Member register(MemberRegisterRequest registerRequest) {
    checkDuplicateEmail(registerRequest);

    Member member = Member.register(registerRequest, passwordEncoder);

    memberRepository.save(member);

    sendWelcomeEmail(member);

    return member;
}
```

<br>

## 애플리케이션 서비스 테스트
- 구현체가 아닌 인터페이스(`MemberRegister`)를 기준으로 테스트한다 → 내부 구현이 바뀌어도 테스트를 고칠 일이 적다
- 단위 테스트에서는 DB 나 Email 발송 같은 외부 의존성을 Stub 이나 Mock 으로 대체한다
  - DB 까지 확인하는 통합 테스트에서는 H2 를 사용할 수 있다

### 단위테스트

| | Stub | Mock |
|---|---|---|
| **역할** | 정해진 응답을 돌려준다 | 기대한 상호작용이 일어났는지 검증한다 |
| **검증 대상** | 실행 결과(상태) | 호출 여부와 파라미터(행위) |
| **예** | `MemberRepositoryStub` | `EmailSenderMock` |

#### Stub 으로 회원 등록 테스트하기 
- fixture 로 구현한 테스트용 passwordEncoder는 생성자로 직접 전달하고, Repository 와 EmailSender 는 인터페이스를 구현한 Stub 을 만들어 전달한다
- 원하는 응답값을 return 하도록 구현한다
- `ReflectionTestUtils` 는 setter 가 없는 private 필드에 값을 넣어 주는 도구로, 여기서는 DB 가 ID 를 생성해 주는 동작을 흉내 낸다
- EmailSender 는 응답값이 없어 결과로 확인할 수 없고, Stub 은 호출을 기록하지 않으므로 메일 발송을 요청했는지 검증할 수 없다 → Mock 이 필요하다
- Stub 은 인터페이스를 구현하므로, 인터페이스에 메서드가 추가될 때마다 Stub 에도 구현해야 해서 번거롭다

```java
@Test
void registerTestStub() {
    MemberRegister register = new MemberService(
            new MemberRepositoryStub(),
            new EmailSenderStub(),
            MemberFixture.createPasswordEncoder()
    );

    Member member = register.register(MemberFixture.createMemberRegisterRequest());

    assertThat(member.getId()).isNotNull();
    assertThat(member.getStatus()).isEqualTo(MemberStatus.PENDING);
}

static class MemberRepositoryStub implements MemberRepository {
    @Override
    public Member save(Member member) {
        ReflectionTestUtils.setField(member, "id", 1L);
        return member;
    }

    @Override
    public Optional<Member> findByEmail(Email email) {
        return Optional.empty();
    }
}

static class EmailSenderStub implements EmailSender {
    @Override
    public void send(Email email, String subject, String body) {

    }
}
```

#### Mock 으로 회원 등록 테스트하기
- Mock 은 적절한 응답을 넘겨주는 것 뿐 아니라 오브젝트가 테스트를 수행하는 동안 어떤 상호작용을 하는지도 같이 검증한다 
- 실제 Mock 을 호출했는지, 로직 수행 이후 기대하는 값과 같은지 검증해야 한다
```java
@Test
void registerTestMock() {
    EmailSenderMock emailSenderMock = new EmailSenderMock();
    MemberRegister register = new MemberService(
            new MemberRepositoryStub(), emailSenderMock, MemberFixture.createPasswordEncoder()
    );

    Member member = register.register(MemberFixture.createMemberRegisterRequest());

    assertThat(member.getId()).isNotNull();
    assertThat(member.getStatus()).isEqualTo(MemberStatus.PENDING);

    assertThat(emailSenderMock.getTos()).hasSize(1);
    assertThat(emailSenderMock.getTos().getFirst()).isEqualTo(member.getEmail());
}

static class EmailSenderMock implements EmailSender {
    List<Email> tos = new ArrayList<>();

    public List<Email> getTos() {
        return tos;
    }

    @Override
    public void send(Email email, String subject, String body) {
        tos.add(email);
    }
}
```

#### Mockito 로 회원 등록 테스트하기
- Mockito 를 사용하면 좀 더 간편하게 Mock 을 생성하고 검증할 수 있다 
- 따로 구현체를 만들지 않고 `Mockito.mock()`을 통해 구현체를 받아온다 
- `Mockito.verify()` 로 메서드가 기대한 파라미터로 호출되었는지 간편하게 검증할 수 있다
```java
@Test
void registerTestMockito() {
    EmailSender emailSenderMock = Mockito.mock(EmailSender.class);
    MemberRegister register = new MemberService(
            new MemberRepositoryStub(), emailSenderMock, MemberFixture.createPasswordEncoder()
    );

    Member member = register.register(MemberFixture.createMemberRegisterRequest());

    assertThat(member.getId()).isNotNull();
    assertThat(member.getStatus()).isEqualTo(MemberStatus.PENDING);

    Mockito.verify(emailSenderMock).send(eq(member.getEmail()), any(), any());
}
```

<br>

### 통합 테스트 (`@SpringBootTest`)
- `@SpringBootTest` 는 실제 스프링 컨테이너를 띄우고, 등록된 빈을 주입받아 테스트한다
- 테스트 간 영향을 주지 않기 위해 `@Transactional` 을 붙여 테스트마다 작업이 끝나면 롤백하도록 한다

#### 테스트용 빈 생성하기
- 아직 구현체가 없거나, 메일 발송처럼 테스트에서 실제로 실행하기 어려운 빈은 테스트용 설정으로 따로 등록한다
- 애플리케이션에 실제 구현체(`DummyEmailSender`)가 있어도 테스트용 빈이 주입된다
  - 같은 타입의 빈이 여러 개이면 파라미터 이름(`emailSender`)과 이름이 같은 빈이 선택되기 때문이다
  - 이름에 의존하지 않고 테스트용 빈을 우선 사용하려면 `@Primary` 를 붙인다
- `@TestConfiguration` 을 별도 클래스로 만들면 컴포넌트 스캔에서 제외되므로, 사용할 테스트 클래스에서 `@Import` 해야 한다

```java
// 테스트용 빈 
@TestConfiguration
public class SplearnTestConfiguration {
    @Bean
    public EmailSender emailSender() {
        return (email, subject, body) -> System.out.println("Sending email: " + email);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return MemberFixture.createPasswordEncoder();
    }
}

// TEST 에서 import 하기
@SpringBootTest
@Import(SplearnTestConfiguration.class)
public class MemberRegisterTest { ..}
```

#### class 대신 record 로 테스트 작성하기
- 테스트 클래스에 생성자 주입을 위해 인터페이스 `@Autowired` 코드가 늘어나는 걸 간단히 하기위해 `record` 를 사용할 수 있다 
- JUnit 은 생성자 파라미터에 넣을 값을 몰라 `ParameterResolver` 오류가 발생한다 (record 뿐 아니라 일반 클래스의 생성자 주입도 같다)
- 파라미터를 스프링 컨테이너에서 가져오도록 설정하면 해결된다
```java
@TestConstructor(autowireMode = TestConstructor.AutowireMode.ALL)
```
- 모든 테스트 클래스에 필요한 공통 설정이므로, JUnit 설정 파일로 일괄 적용할 수 있다 (이 경우 `@TestConstructor` 는 필요 없다)
```properties
# test/resources/junit-platform.properties
spring.test.constructor.autowire.mode=all
```
- 최종 테스트 코드
```java
@SpringBootTest
@Transactional
@Import(SplearnTestConfiguration.class)
record MemberRegisterTest(MemberRegister memberRegister) {
    @Test
    void register() {
        Member member = memberRegister.register(MemberFixture.createMemberRegisterRequest());

        assertThat(member.getId()).isNotNull();
        assertThat(member.getStatus()).isEqualTo(MemberStatus.PENDING);
    }
}
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) <br>
[Spring Boot - Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) <br>
[Spring Framework - Spring JUnit Jupiter Testing Annotations](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-junit-jupiter.html)
