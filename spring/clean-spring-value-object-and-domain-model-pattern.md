## (spring) 값 객체와 도메인 모델 패턴
> 값 객체(Value Object), 도메인 모델 패턴의 두 가지 스타일

<br>

## 값 객체(Value Object)
- 도메인 모델에서 식별자가 필요하지 않고 속성/값으로만 구별되는 오브젝트 → 값이 같으면 같은 객체(동등성)
- 엔티티가 너무 많은 책임을 가지는 것을 방지하고 특정 속성 관련 행위를 분리한다 
- 생성 이후에 상태가 변하지 않고, 바꾸기 위해서는 새 객체로 교체한다 (record 활용)
- 생성 시점에 스스로를 검증하여 유효한 상태로만 존재하는 객체를 만든다 

### Email 값 객체 생성하기
- email 패턴을 검증할 수 있는 로직이 엔티티에 들어가면 책임이 섞이고 로직이 중복되므로, 값 객체로 분리한다 
- 불변성을 쉽게 보장하기 위해 record 로 생성한다 
```java
public class Member {
    private Email email;
    ..
}

public record Email(String address) {
    private static final Pattern EMAIL_PATTERN =
            Pattern.compile("^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,7}$");

    public Email { // 검증 로직
        if(!EMAIL_PATTERN.matcher(address).matches()) {
            throw new IllegalArgumentException("이메일 형식이 바르지 않습니다: " + address);
        }
    }
}
```
- 동등성 검증하기
```java
@Test
void equality() {
    var email1 = new Email("toby@splearn.app");
    var email2 = new Email("toby@splearn.app");

    assertThat(email1).isEqualTo(email2);
}
```

<br>

## 도메인 모델 패턴의 두 가지 스타일
#### 단순 도메인 모델 (Simple Domain Model)
- 테이블 하나에 도메인 객체 하나가 대응
- 객체 구조가 DB 구조와 거의 같아서 저장하고 조회하기 간편하다

```java
public class Member {
    private Long id;
    private String email;        // 컬럼 그대로
    private String nickname;
    private String passwordHash;
    private String status;

    public void activate() { this.status = "ACTIVE"; }
}
```

#### 풍성한 도메인 모델 (Rich Domain Model)
- 상속, 전략, GoF 디자인 패턴, 객체끼리의 복잡한 연관 관계를 사용하여 복잡한 로직에 적합하다
- 객체 구조와 테이블 구조가 달라져서 DB 에 매핑하기 어렵다 → JPA 활용
```java
@Entity
public class Member {
    @Embedded
    private Email email;
    private MemberStatus status;  // Enum
}

@Embeddable
public record Email(String address) { ... }
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) 