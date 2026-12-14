## (spring) 도메인 모델 개발하기
> 스프링을 이용한 null 안정성 확보, 정적 팩토리 메서드 사용, 코드 개선 방법(캡슐화, record 사용)

<br>

### 스프링을 이용한 NULL 안정성 확보
- Java 컴파일러는 Null 여부를 추적하지 않기 때문에 실행 전에 Null 값 유무를 알 수 없다 
- 컴파일러에서 감지가 안되기 때문에 SpotBugs 같은 분석 도구를 사용하여 의도하지 않은 Null 이 들어가면 빌드를 막는다 
- SpotBugs는 JSR-305 기반이라 Spring 7 권장 방식인 JSpecify(`@NullMarked`)는 제대로 인식하지 못할 수 있다

#### 1. NonNull 애노테이션 적용
- Null 을 허용하지 않는 필드에 `@NonNull` 애노테이션을 사용한다
```java
static void print(@NonNull String name) {..}
```
- 만약 특정 패키지 대부분이 Null 을 허용하지 않는다면, `package-info.java` 에 디폴트 설정을 명시할 수 있다
```java
@NonNullApi  
package tobyspring.splearn.domain;  
  
import org.springframework.lang.NonNullApi;
```
- Null 이 가능한 필드는 명시적으로 `@Nullable` 애노테이션을 사용한다
```java
private Member(String email, @Nullable String nickname, String passwordHash) { ..}
```


#### 2. SpotBugs 를 통한 정적 분석
- [공식 문서](https://plugins.gradle.org/plugin/com.github.spotbugs) 에 plugin 을 복사하여 `build.gradle` 에 추가하면 알아서 task 로 들어간다 
```gradle
plugins {
  id("com.github.spotbugs") version "6.5.15"
}
```

- gradle 사이드 탭에서 verification > spotbugsMain 을 클릭하여 결과를 확인할 수 있다
```console
> Task :spotbugsMain
H C NP: Null passed for non-null parameter of print(String) in tobyspring.splearn.NonNullRunner.main(String[])  At NonNullRunner.java:[line 8]
M B CT: Exception thrown in class tobyspring.splearn.domain.Member at new tobyspring.splearn.domain.Member(String, String, String) will leave the constructor. The object under construction remains partially initialized and may be vulnerable to Finalizer attacks.  At Member.java:[line 22]

> Task :spotbugsMain FAILED

[Incubating] Problems report is available at: file:///C:/lectures/splearn/build/reports/problems/problems-report.html
3 actionable tasks: 2 executed, 1 up-to-date

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':spotbugsMain' (registered by plugin 'com.github.spotbugs').
> A failure occurred while executing com.github.spotbugs.snom.internal.SpotBugsRunnerForHybrid$SpotBugsExecutor
   > Verification failed: SpotBugs ended with exit code 1.
```

<br> 

### 정적 팩토리 메서드 활용
- 단순히 값을 초기화하는 것 뿐 아니라 행위가 필요한 경우, 생성자 대신 정적 팩토리 메서드를 활용할 수 있다
- 정적 팩토리 메서드를 사용하면 이름으로 의도를 드러낼 수 있다 
- 생성자를 private 으로 막아, 반드시 팩토리 메서드를 거쳐야만 객체를 만들 수 있도록 한다 

```java
public class Member {
    private String email;
    private String nickname;
    private String passwordHash;
    private MemberStatus status;

    private Member() {}

    public static Member create(String email, String nickname, String password,
                                  PasswordEncoder passwordEncoder) {
        Member member = new Member();
        member.email = email;
        member.nickname = nickname;
        member.passwordHash = passwordEncoder.encode(password); // 행위
        member.status = MemberStatus.PENDING;                    // 규칙 강제
        return member;
    }
}
```

<br>

### 캡슐화
- Member 의 상태를 꺼내서 바깥에서 판단하는 코드가 흩어져 있으면 응집도가 떨어지고 같은 판단이 여러 곳에 중복될 수 있다 
- Member 내부의 변화에 Member 를 사용하는 외부 코드가 영향을 받지 않도록 한다 
```java
// 변경전
if(member.getStatus() == MemberStatus.ACTIVE) { ..}

// 변경후
if(member.isActive()) { ..}
```

<br>

### record 활용
- 파라미터를 record 로 묶으면 인자 수가 줄고 이름으로 접근할 수 있어 실수가 줄어든다
- builder 는 호출하지 않은 필드가 null로 남고 컴파일 시점에 확인할 수 없으므로 조심해서 사용한다
```java
// Member
public static Member create(MemberCreateRequest createRequest, PasswordEncoder passwordEncoder) {  
    return new Member(createRequest.email(), createRequest.nickname(), passwordEncoder.encode(createRequest.password()));  
}

// MemberCreateRequest
public record MemberCreateRequest(String email, String nickname, String password) {  
}
```
- 위 방식은 메서드 내부에서 순서가 엇갈려 잘못된 값이 들어갈 수 있으므로, 정적 팩토리 안에서 필드 이름으로 직접 대입한다
```java
public static Member create(MemberCreateRequest createRequest, PasswordEncoder passwordEncoder) {  
    Member member = new Member();  
  
    member.email = Objects.requireNonNull(createRequest.email());  
    member.nickname = Objects.requireNonNull(createRequest.nickname());  
    member.passwordHash = Objects.requireNonNull(passwordEncoder.encode(createRequest.password()));  
  
    member.status = MemberStatus.PENDING;  
  
    return member;  
}
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) 