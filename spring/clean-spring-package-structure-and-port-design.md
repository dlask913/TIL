## (spring) 헥사고날 아키텍처 패키지 구조와 포트 설계
> 패키지 구조, 도메인 용어에 맞는 이름, 포트의 엔티티 반환, 포트 주석, 인터페이스의 위치

<br>

## 헥사고날 아키텍처 패키지 구조
- 계층별로 상위 패키지를 분리하는 것을 추천한다 (도메인, 애플리케이션, 어댑터)
- 애플리케이션이 정의한 포트는 별도 패키지로 구분한다 (provided, required)
- 의존 방향: adapter → application → domain

```
splearn
├── domain              # 엔티티, 값 객체, 도메인 규칙
├── application         # 애플리케이션 서비스 (포트 구현, 작업 흐름 조정)
│   ├── provided        # 애플리케이션이 제공하는 포트
│   └── required        # 애플리케이션이 필요로 하는 포트
└── adapter             # 외부 기술과 포트를 연결
    ├── webapi          # HTTP 요청을 받아 provided 포트를 호출
    ├── persistence     # DB 저장, 조회
    ├── integration     # 메일 등 외부 시스템 연동
    └── security        # 비밀번호 암호화 등 보안 기술
```

<br>

## 도메인 용어에 맞게 이름 변경하기
- `create`(생성)는 객체를 만든다는 기술적인 표현이고, `register`(등록)는 회원이 서비스에 가입한다는 도메인의 행위를 드러낸다
- 용어가 바뀌면 문서와 코드의 한글/영어 표기를 모두 함께 변경한다 (유비쿼터스 언어)
- 도메인 모델은 한 번에 완성되지 않으며, 이해가 깊어질수록 용어와 코드를 계속 다듬는다

| 대상 | 변경 전 | 변경 후 |
|---|---|---|
| 도메인 모델 문서 | 회원 생성 | 회원 등록 |
| 정적 팩토리 메서드 | `Member.create()` | `Member.register()` |
| 요청 record | `MemberCreateRequest` | `MemberRegisterRequest` |

```java
// 변경 전
Member member = Member.create(createRequest, passwordEncoder);

// 변경 후
Member member = Member.register(registerRequest, passwordEncoder);
```

<br>

## 포트(인터페이스)에서 엔티티를 반환해도 괜찮을까?
![포트의 엔티티 반환](images/clean-spring-port-returns-entity.svg)

- 제공 포트(provided)가 엔티티를 반환하고 컨트롤러(어댑터)에서 응답 DTO 로 변환하는 방식도 괜찮다
- 의존 방향이 안쪽으로 향하므로 아키텍처 원칙에 어긋나지 않는다 (adapter → application → domain)
- 애플리케이션 계층이 응답 형식을 신경 쓰지 않아도 되고 어댑터마다 필요한 형태로 변환할 수 있다

```java
// application.provided
public interface MemberRegister {
    Member register(MemberRegisterRequest request);
}

// adapter.webapi
@PostMapping("/api/members")
public MemberRegisterResponse register(@RequestBody @Valid MemberRegisterRequest request) {
    Member member = memberRegister.register(request);

    return MemberRegisterResponse.of(member);
}
```

<br>

## 포트에 주석달기
- 포트는 애플리케이션이 외부와 맺는 약속이므로, 구현을 보지 않아도 의도와 사용법을 알 수 있는 것이 좋다
```java
/**  
 * 이메일을 발송한다  
 */  
public interface EmailSender {  
    void send(Email email, String subject, String body);  
}  

/**  
 * 회원의 등록과 관련된 기능을 제공한다  
 */  
public interface MemberRegister {  
    Member register(MemberRegisterRequest registerRequest);  
}
```

<br>

## 인터페이스는 사용하는 계층에 둔다
![인터페이스의 위치](images/clean-spring-interface-location.svg)

- PasswordEncoder 는 외부(어댑터)가 구현한다는 점에서 required port 와 역할이 같지만 도메인 패키지에 있다
- 핵심은 PasswordEncoder 를 쓰는 주체이다 
- 쓰는 쪽이 Member 이고 도메인에 있기 때문에 도메인 계층에 두는 것이 맞다 
- 만약 application.required 에 둔다면 Member(도메인) → PasswordEncoder(애플리케이션) 의 의존 관계를 갖기 때문에 방향이 거꾸로 된다 
```java
package tobyspring.splearn.domain;
import tobyspring.splearn.application.required.PasswordEncoder; // 도메인 → 애플리케이션 (잘못된 예)
```
- domain 패키지에 두면 같은 패키지라 import 가 필요 없고 도메인은 바깥을 알 필요가 없다 
```java
package tobyspring.splearn.adapter.security;
import tobyspring.splearn.domain.PasswordEncoder; // 어댑터 → 도메인 (올바른 예)

public class SecurePasswordEncoder implements PasswordEncoder { ... }
```
- 반면 EmailSender 는 애플리케이션 서비스가 사용하므로 application.required 에 둔다

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) 
