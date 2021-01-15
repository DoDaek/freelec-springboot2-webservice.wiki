1. 프로젝트에 Spring Data Jpa 적용하기
    - `build.gradle`에 `org.springframework.boot:spring-boot-starter-data-jpa`등록하기
        + 스프링 부트용 Spring Data Jpa 추상화 라이브러리입니다.
        + 스프링 부트 버전에 맞춰 자동으로 JPA관련 라이브러리들의 버전을 관리해줍니다.
    - `build.gradle`에 `com.h2database:h2`등록하기
        + 인메모리 관계형 데이터베이스입니다.
        + 별도으 설치가 필요 없이 프로젝트 의존성만으로 관리할 수 있습니다.
        + 메모리에서 실행되기 때문에 애플리케이션을 재시작할 때마다 초기화된다는 점을 이용하여 데스트 용도로 많이 사용됩니다.
        + JPA의 테스트, 로컬 환경에서의 구동에서 사용할 예정입니다.

---

2. `domain` 패키지
    - 도메인을 담을 패키지입니다.
    - 게시글, 댓글, 회원, 정산, 결제 등 소프트웨어에 대한 요구사항 혹은 문제 영역이라고 생각하면 됩니다.

> 용어에 대한 어색함을 해결할 수 있을 것인가...

---

3. 어노테이션 순서
    - 정해진 어노테이션 작성 순서는 없습니다.( -> 찾아봐야함. )
    - 책에서는 주요 어노테이션을 클래스에 가깝게 둡니다.
    - ex. `@Entity`, `@NoArgsConstructor`, `@Getter`
        + `@Entity`는 JPA의 어노테이션이며, `@NoArgsConstructor`, `@Getter`는 롬복의 어노테이션입니다.
        + 롬복은 코드를 단순화시켜 주지만 필수 어노테이션은 아닙니다.
        + 주요 어노테이션인 `@Entity`는 클래스에 가깝게 두고, 롬복 어노테이션은 그 위로 둡니다.
    - 코틀린 등의 새 언어 전환으로 롬복이 더 이상 필요없을 경우 쉽게 삭제할 수 있습니다.

---

4. Entity 클래스
    - 실제 DB의 테이블과 매칭될 클래스입니다.
    - JPA를 사용하시면 DB 데이터에 작업할 경우 실제 쿼리를 날리기보다는, 이 Entity 클래스의 수정을 통해 작업합니다.
    - JPA에서 제공하는 어노테이션들이 있습니다.
        + [Spring Annotation 정리](https://github.com/DoDaek/freelec-springboot2-webservice/wiki/Spring-Annotation-%EC%A0%95%EB%A6%AC)에서 확인해주세요. 

---

5. Entity의 PK
    - 웬만하면 Entity의 `PK`는 `Long` 타입의 `Auto_increment`를 추천합니다.
        + MySQL 기준으로 `bigint` 타입
    - 주민등록번호와 같이 비즈니스상 유니크 키나, 여러 키를 복합키로 `PK`를 잡을 경우 난감한 상황이 종종 발생합니다.
        + `FK`를 맺을 때 다른 테이블에서 복합키 전부를 갖고 있거나, 중간 테이블을 하나 더 둬야 하는 상황이 발생합니다.
        + 인덱스에 좋은 영향을 끼치지 못합니다.
        + 유니크한 조건이 변경될 경우 `PK` 전체를 수정해야 하는 일이 발생합니다.
    - 주민등록번호, 복합키 등은 유니크 키로 별도로 추가하시는 것을 추천드립니다.

---

6. Posts 클래스의 특이점
    - `Setter` 메소드가 없습니다.
    - 자바빈 규약을 생각하면서 `getter`/`setter`를 무작정 생성하는 경우가 있습니다.
    - 이렇게 되면 해당 클래스의 인스턴스 값들이 언제 어디서 변해야 하는지 코드상으로 명확하게 구분할 수가 없어, 차후 기능 변경 시 정말 복잡해집니다.
    ```
    // 잘못된 사용 예
    public class Order {
        public void setStatus(boolean status) {
            this.status = status;
        }
    }
    
    public void 주문서비스의_취소이벤트() {
        order.setStatus(false);
    }
    ```
    ```
    // 올바른 사용 예
    public class Order {
        public void cancelOrder() {
            this.status = false;
        }
    }
    
    public void 주문서비스의_취소이벤트() {
        order.cancelOrder();
    }
    ```

---

7. `Setter`가 없는 상황에서 어떻게 값을 채워 DB에 삽입해야 할까요?
    - 기본적인 구조는 생성자를 통해 최종값을 채운 후 DB에 삽입하는 것이며, 값 변경이 필요한 경우 해당 이벤트에 맞는 `public` 메소드를 호출하여 변경하는 것을 전제로 합니다.
    - 생성자 대신에 @Builder를 통해 제공되는 빌더 클래스를 사용합니다.
    - 생성자나 빌더나 생성 시점에 값을 채워주는 역할은 똑같습니다. 다만, 생성자의 경우 지금 채워야 할 필드가 무엇인지 명확히 지정할 수가 없습니다.
    - 다음과 같은 생성자가 있다면 a와 b의 위치를 변경해도 코드를 실행하기 전까지는 문제를 찾을 수가 없습니다.
    ```
    public Example(String a, String b) {
        this.a = a;
        this.b = b;
    }
    ```
    - 하지만 빌더를 사용하게 되면 다음과 같이 어느 필드에 어떤 값을 채워야 할지 명확하게 인지할 수 있습니다.
    ```
    Example.builder()
        .a(a)
        .b(b)
        .build();
    ```

---

8. Database로 접근하게 해줄 JpaRepository
    - 보통 ibatis나 MyBatis 등에서 Dao라고 불리는 DB Layer 접근자입니다.
    - JPA에선 Repository라고 부르며 인터페이스로 생성합니다.
    - 단순히 인터페이스를 생성 후, `JpaRepository<Entity 클래스, PK 타입>`를 상속하면 기본적인 CRUD 메소드가 자동으로 생성됩니다.
    - `@Repository`를 추가할 필요도 없습니다.
    - 주의하실 점은 `Entity` 클래스와 기본 `Entity` Repository는 함께 위치해야 하는 점입니다.
    - `Entity` 클래스는 기본 Repository 없이는 제대로 역할을 할 수가 없습니다.
    - 나중에 프로젝트 규모가 커져 도메인별로 프로젝트를 분리해야 한다면 이때 Entity 클래스와 기본 Repository는 함께 움직여야 하므로 도메인 패키지에서 함께 관리합니다.