## (spring) JPA 와 도메인 모델
> 데이터 모델과 도메인 모델의 분리, JPA 가 해결하는 패러다임 불일치, Spring Data JPA

<br>

## 데이터 모델과 도메인 모델
- 데이터 모델: DB 에 접근하기 위해 필요한 자바 오브젝트 (ex> JPA 엔티티)
- 도메인 모델: 시스템에 적용하고자 하는 개념적인 모델

### 데이터 모델과 도메인 모델 분리하기
![데이터 모델과 도메인 모델 분리](images/clean-spring-separate-data-model.svg)

1. 어댑터 계층에 `MemberEntity` 와 같은 JPA 엔티티를 별도로 구현한다
2. 도메인 오브젝트와 JPA 엔티티를 서로 변환하는 `MemberJpaRepository` 와 같은 어댑터를 구현한다
3. 모든 JPA 관련 애노테이션은 도메인 모델이 아닌 JPA 엔티티에 작성한다

→ 데이터 저장 기술이 바뀌어도 도메인 로직을 담은 코드는 거의 변경되지 않는다

#### 분리해야 할까?
| 상황 | 분리 | 이유 |
|---|---|---|
| 레거시 DB 에 도메인 모델을 적용하는 등 두 모델이 너무 다른 경우 | O | 하나의 클래스로 매핑하기 어렵다 |
| 도메인 모델이 너무 복잡해 데이터 모델과 간단히 매핑되지 않는 경우 | O | 단, 대부분의 복잡한 매핑은 JPA 가 충분히 지원한다 |
| 데이터 저장 기술이 바뀔 것에 대비하는 경우 | X | 거의 일어나지 않으며, JPA 애노테이션은 도메인 로직의 동작을 바꾸지 않는다 |
| JPA 애노테이션이 많아 가독성이 떨어지는 경우 | X | 속성 하나를 추가할 때마다 3개 이상의 파일을 변경해야 해, 오히려 복잡해지고 버그가 생기기 쉽다 |

<br>

## JPA 기술의 정체성
- ORM(Object/Relational Mapping): 객체지향 모델과 관계형 DB 의 패러다임 불일치를 해결하는 기술
  - SQL 의 실행 결과를 객체에 옮겨 담는 SQL 매핑(ex> MyBatis)과 달리, 객체와 테이블의 관계를 매핑하면 SQL 은 JPA 구현체가 생성한다
- JPA 의 목표: 자바 개발자가 **자바 도메인 모델을 사용해** 관계형 DB 의 데이터를 관리할 수 있도록 표준 ORM 기능을 제공하는 것
- JPA 의 엔티티: **경량 영속 도메인 오브젝트** (lightweight persistent domain object)
  - 즉, 엔티티는 단순히 테이블을 옮긴 클래스가 아니라 DB 에 저장할 수 있는 도메인 오브젝트이다
- JPA 는 표준이고, Hibernate 는 이를 구현한 구현체이다

<br>

## 도메인 모델 패턴과 패러다임 불일치
- 단순한 도메인 모델은 테이블과 클래스가 거의 1:1 로 매핑된다
- **복잡한 도메인 모델은 DB 매핑이 어렵다**는 문제가 있다 → JPA(ORM) 기술로 해결한다

| 불일치 | 객체 | 관계형 DB | JPA 의 해결 방법 |
|---|---|---|---|
| **세분성** (Granularity) | 작은 클래스로 나눈다 | 하나의 테이블에 담는다 | `@Embedded`, `@Embeddable` |
| **상속** (Subtype) | 상속이 있다 | 상속이 없다 | `@Inheritance` |
| **정체성** (Identity) | `==`, `equals()` | 기본 키(PK) | 영속성 컨텍스트 |
| **연관** (Association) | 참조 (방향이 있다) | 외래 키(FK) (방향이 없다) | `@ManyToOne`, `@OneToMany` |
| **데이터 탐색** (Navigation) | 참조를 따라 하나씩 이동한다 | JOIN 으로 한 번에 조회한다 | 지연 로딩, fetch join |

#### 1. 세분성 불일치
- 객체는 `Member`, `Email` 두 개의 클래스지만, 테이블은 `member` 하나이다
```java
@Entity
public class Member {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Embedded
    private Email email; // 별도 테이블이 아닌 member 테이블의 컬럼으로 저장된다
}

@Embeddable
public record Email(String address) { }
```

#### 2. 상속 불일치
- 객체는 `Lecture` 를 상속해 종류를 나누지만, 테이블에는 상속이 없다
```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE) // 하나의 테이블에 저장하고
@DiscriminatorColumn(name = "type")                   // type 컬럼으로 종류를 구분한다
public abstract class Lecture {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
}

@Entity
public class VideoLecture extends Lecture { private int playTime; }

@Entity
public class LiveLecture extends Lecture { private LocalDateTime startAt; }
```

#### 3. 정체성 불일치
- DB 는 PK 가 같으면 같은 데이터지만, 자바는 PK 가 같아도 따로 생성한 객체면 `==` 비교가 false 이다
- JPA 는 같은 영속성 컨텍스트 안에서 PK 가 같으면 같은 객체를 반환한다
```java
// 직접 객체를 만드는 경우 (ex> JDBC)
Member a = findMember(1L); // 조회할 때마다 new Member()
Member b = findMember(1L);
a == b; // false

// JPA
Member a = entityManager.find(Member.class, 1L);
Member b = entityManager.find(Member.class, 1L); // 1차 캐시에서 반환
a == b; // true
```

#### 4. 연관 불일치
- 객체는 참조가 있는 쪽에서만 이동할 수 있지만, 테이블은 FK 하나로 양쪽에서 JOIN 할 수 있다
```java
@Entity
public class Enrollment { // 수강 신청
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id") // 객체의 참조를 FK 로 매핑한다
    private Member member;
}
```
- `enrollment.getMember()` 는 가능하지만, `Member` 에 참조가 없으면 `member.getEnrollments()` 는 불가능하다

#### 5. 데이터 탐색 불일치
- 객체는 참조를 따라 하나씩 이동하지만, DB 를 그렇게 조회하면 쿼리가 여러 번 실행된다
```java
List<Enrollment> enrollments = enrollmentRepository.findAll(); // 쿼리 1번

for (Enrollment enrollment : enrollments) {
    enrollment.getMember().getNickname(); // 회원마다 쿼리가 추가로 실행된다 (N+1 문제)
}
```
```java
// fetch join: 필요한 데이터를 JOIN 으로 한 번에 조회한다
@Query("select e from Enrollment e join fetch e.member")
List<Enrollment> findAllWithMember();
```
- 지연 로딩은 필요한 시점에 조회해 객체처럼 탐색할 수 있게 해 주지만, 위와 같은 성능 문제는 개발자가 직접 고려해야 한다

<br>

## Spring Data JPA
- 정확히는 JPA 를 직접 사용하지 않고, JPA 를 기반으로 하는 Spring Data JPA 를 사용한다
- Spring Data: 다양한 데이터 저장소(관계형 DB, 비관계형 DB, 클라우드 기반 데이터 서비스)에 일관된 프로그래밍 모델로 접근하도록 해 준다
  - 일관된 프로그래밍 모델: 저장소의 종류와 관계없이 비슷한 방식으로 데이터에 접근한다
  - 데이터 저장소의 고유한 특성은 그대로 활용할 수 있다
  - 반복되는 코드(보일러플레이트)가 줄어든다
  - 필요한 기능을 추가하는 등 확장하기 쉽다

- DDD 에서는 모든 엔티티가 아니라 애그리거트 루트마다 리포지토리를 만든다
  - 애그리거트: 함께 변경되는 객체의 묶음, 애그리거트 루트: 그 묶음을 대표하는 엔티티

```java
public interface MemberRepository extends Repository<Member, Long> {
    Member save(Member member);
}
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) <br>
[Jakarta Persistence 3.2 Specification](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2) <br>
[Hibernate - What is Object/Relational Mapping?](https://hibernate.org/orm/what-is-an-orm/) <br>
[Spring Data](https://spring.io/projects/spring-data) <br>
[Spring Data - Core concepts](https://docs.spring.io/spring-data/commons/reference/repositories/core-concepts.html)
