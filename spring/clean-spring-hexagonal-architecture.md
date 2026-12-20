## (spring) 헥사고날 아키텍처
> 계층형 아키텍처, 헥사고날 아키텍처의 구조와 특징, 사실과 오해, 헥사고날과 도메인 모델 패턴을 적용한 대칭형 계층 구조

<br>

## 계층형 아키텍처(Layered Architecture)
- 시스템을 계층으로 나누어 구조화하는 아키텍처 스타일
- 상위 계층이 하위 계층의 서비스를 사용하는 하향식 흐름이며, 의존 방향은 단방향이어야 한다
- 각 계층은 하위 계층의 내부 작동 방식을 알지 못하고, 제한된 인터페이스만 사용한다 (캡슐화)
- 한 계층의 변경이 다른 계층에 주는 영향을 최소화한다

### 3계층 아키텍처
![3계층 아키텍처](images/clean-spring-layered-architecture.svg)

- 요청 → Presentation → Domain → Infrastructure

### 도메인 계층을 구성하는 방법
#### 1. 트랜잭션 스크립트(Transaction Script)
- 도메인 로직을 작업 단위의 절차형 API 로 만들어 제공한다

#### 2. 도메인 모델 패턴(Domain Model Pattern)
- 도메인 모델 위에 애플리케이션 서비스 계층을 두고, 이를 통해 도메인 모델의 기능을 사용한다 (4계층 아키텍처)
- 요청 → Presentation → Application → Domain → Infrastructure

### 완화된 계층형 아키텍처(Relaxed Layered Architecture)
- 바로 아래 계층만 사용하는 것이 이상적이지만, 방향만 같다면 중간 계층을 건너뛸 수 있다
- ex> 애플리케이션 서비스 계층에서 도메인 계층을 거치지 않고 인프라 계층을 바로 사용

<br>

## 헥사고날 아키텍처(Hexagonal Architecture)
![헥사고날 아키텍처](images/clean-spring-hexagonal-architecture.svg)

- 2005년 앨리스터 코번(Alistair Cockburn)이 제안한 아키텍처
- 위에서 아래로 흐르는 비대칭 구조의 계층형과 달리, 애플리케이션의 내부와 외부로 구분하는 대칭형(symmetric) 구조
- 육각형은 대칭 구조를 표현하기 위한 모양일 뿐, 6개의 면에 특별한 의미는 없다
- 헥사곤은 애플리케이션, 앱, 코어 시스템, SuD(System under Development), SuT(System under Test) 등 여러가지 이름으로 불린다
- 애플리케이션(헥사곤)은 다양한 액터와 포트(인터페이스)를 통해 소통하고 어댑터가 포트를 실제 기술과 연결한다
- 테스트에서는 실제 어댑터 대신 Mock 같은 대역을 연결하여 외부 시스템 없이 애플리케이션을 검증할 수 있다
- 이후 구조의 핵심을 드러내는 포트와 어댑터 아키텍처로 이름이 바뀌었지만 헥사고날이라는 이름이 여전히 더 널리 쓰인다
- 도메인 주도 설계(DDD)의 아키텍처는 초기에 4계층 아키텍처로 소개되었으나, 이후 도메인을 외부 기술로부터 더 잘 분리할 수 있는 헥사고날 아키텍처가 함께 널리 쓰이게 되었다

#### 헥사곤의 내부
- 쉽게 변하지 않는 중요한 도메인 로직을 담은 애플리케이션 코어
- 다음 두 가지 방식으로 구성할 수 있다
  - 도메인 로직을 가진 트랜잭션 스크립트
  - 애플리케이션 서비스 + 도메인 모델 패턴으로 만든 도메인

#### 헥사곤의 외부
- 헥사곤과 상호작용하는 모든 것 → 액터(Actor)
- ex> 사용자, 브라우저, CLI, 운영 환경, DB, 메시징 시스템, 메일 시스템, 테스트

#### 특징과 장점
- **테스트 용이성(핵심)**: 운영 시스템에 연결하지 않고 애플리케이션을 테스트할 수 있다
- **외부 교체**: 상호작용하는 액터가 바뀌어도 애플리케이션을 다시 빌드하지 않고 테스트할 수 있고, 시간이 지나며 외부 연결을 다른 것으로 변경할 수 있다
- **도메인 보호**: UI 나 기술 관련 정보가 도메인 로직 안으로 노출되지 않는다
- **도메인 집중**: 기술 요소가 분리되어 도메인 설계에 집중할 수 있다 → 스프링이 추구하는 방향과 비슷하다
- **독립적인 개발**: 컴포넌트를 각각 개발하고 연결하는 방식으로 큰 시스템을 분리할 수 있다

<br>

### 포트 
![포트](images/clean-spring-hexagonal-port.svg)

- 애플리케이션은 포트를 통해 외부 액터와 소통한다
- 포트는 단순한 데이터 통로가 아니라, 명확한 의도(intention)를 가진 대화의 단위이다 (ex> 회원을 등록한다, 이메일을 발송한다)
- 포트는 애플리케이션 내부에 인터페이스로 정의한다

#### 인터페이스 종류
```java
// Provided: 제공하는 기능 (메뉴판)
public interface MemberRegister {
    Member register(MemberRegisterRequest request);
}

// Required: 필요한 기능 (발주서)
public interface EmailSender {
    void send(Email email, String subject, String body);
}

// 애플리케이션: Provided는 구현하고, Required는 호출한다
public class MemberService implements MemberRegister {
    private final EmailSender emailSender;

    public Member register(MemberRegisterRequest request) {
        ...
        emailSender.send(...);
    }
}
```
1. Provided Interface (Lollipop): 애플리케이션이 "제공하는" 기능
 - 애플리케이션이 구현하고 외부(컨트롤러, 테스트)가 호출한다 (ex> MemberRegister)
2. Required Interface (Socket): 애플리케이션이 "필요로 하는" 기능
 - 애플리케이션이 호출하고 외부(어댑터)가 구현한다 (ex> EmailSender, MemberRepository)

<br>

### 어댑터(Adapter)
![어댑터](images/clean-spring-hexagonal-adapter.svg)

- 액터가 애플리케이션의 포트에 직접 연결할 수 없을 때, 인터페이스를 변환하기 위해 어댑터를 사용한다
- 기능 제공 인터페이스(Provided Interface) 쪽: 어댑터가 포트를 **호출**한다
  - ex> 브라우저는 회원 가입 포트를 직접 호출할 수 없으므로, HTTP 요청을 변환해 호출하는 웹 컨트롤러 어댑터를 만든다
- 기능 요구 인터페이스(Required Interface) 쪽: 어댑터가 포트를 **구현**한다
  - ex> 회원 정보 저장 포트는 DB 와 직접 연결할 수 없으므로, 이 인터페이스를 구현한 리포지토리 어댑터를 만든다

<br>

## 사실과 오해

#### (오해) 애플리케이션 내부에 도메인 계층을 만들어야 한다 
- 헥사고날 아키텍처는 애플리케이션 내부 구현에 대한 원칙이나 요구사항이 없다 
- 스파게티 코드, 트랜잭션 스크립트, 도메인 모델 패턴 모두 가능하다 
- 내부를 도메인 계층(Entities, Use Cases)까지 나누도록 제시하는 것은 클린 아키텍처이다

![헥사고날 아키텍처와 클린 아키텍처 비교](images/clean-spring-hexagonal-vs-clean-architecture.svg)

#### (오해) 헥사고날 아키텍처 패키지 구조를 따라야 한다
- 헥사고날 아키텍처가 요구하는 패키지 구조는 없다
- 다만 애플리케이션과 어댑터 패키지를 분리하고, 포트를 구분된 패키지에 두는 것을 권장한다

#### (오해) 포트는 UseCase라는 접미사를 사용한다
- 포트(인터페이스)에는 의도가 드러나는 이름을 사용하면 된다
- For+~ing 스타일의 권장 네이밍(ex> ForGettingTaxRates)이 있지만 반드시 따를 필요는 없다

#### (오해) 애플리케이션에는 도메인 모델만 넣고 JPA 엔티티 등은 어댑터에 둬야 한다
- 애플리케이션 코드와 포트가 외부 기술의 동작에 의존하지 않으면 된다

#### (사실) 헥사고날 아키텍처가 요구하는 것
- 애플리케이션은 외부와의 모든 상호작용을 위해 provided interface와 required interface를 정의한다
- 액터는 정의된 포트(인터페이스)를 통해서만 애플리케이션과 연결한다
- 애플리케이션은 액터에 대한 코드 의존성을 가지지 않는다 (DIP, 의존성 역전 원칙)
- 애플리케이션과 상호작용하는 액터는 런타임 시점에 구성할 수 있어야 한다 (DI, 의존성 주입)
- 포트의 인터페이스에는 특정 기술이 드러나지 않아야 한다 (Http Cookie, JWT 등을 파라미터나 반환 타입으로 사용하지 않는다)

<br>

## 헥사고날과 도메인 모델 패턴을 적용한 대칭형 계층 구조
![대칭형 계층 구조](images/clean-spring-explicit-architecture.svg)

> 참고: [Explicit Architecture 원본 글과 그림 (Herberto Graça)](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/)

- 도메인, 애플리케이션, 어댑터 계층으로 구성되며, **의존 방향은 바깥에서 안으로만** 향한다 (어댑터 → 애플리케이션 → 도메인)
- 도메인 계층: 핵심 업무 규칙을 담은 엔티티와 값 객체. 바깥 계층에 의존하지 않는다
- 애플리케이션 계층: 포트를 정의하고 도메인 객체를 사용해 작업의 흐름을 조정한다
- 어댑터 계층: 외부 기술과 포트 사이를 변환하고 연결한다

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) <br>
[Alistair Cockburn - Hexagonal Architecture (2005년 원문)](https://alistair.cockburn.us/hexagonal-architecture) <br>
[Alistair Cockburn, Juan Manuel Garrido de Paz - Hexagonal Architecture 책 예제 코드 (PDF)](https://alistaircockburn.com/code%20hexarch%20book%20v0.9a.pdf) <br>
[Juan Manuel Garrido de Paz - Hexagonal Architecture](https://jmgarridopaz.github.io/content/hexagonalarchitecture) <br>
[Wikipedia - Hexagonal architecture (software)](https://en.wikipedia.org/wiki/Hexagonal_architecture_%28software%29) <br>
[uml-diagrams.org - UML Component Diagrams Reference](https://uml-diagrams.org/component-diagrams-reference.html) <br>
[Robert C. Martin - The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) <br>
[Herberto Graça - DDD, Hexagonal, Onion, Clean, CQRS, … How I put it all together (Explicit Architecture)](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/)
