# 문법 및 스타일 규칙

## 파일 공통

- 파일의 끝에 개행 추가 (newline-eof)

## 문법 및 스타일

### Class

- class 선언부 아래 개행을 추가한다.
- 필드 선언 시 static과 비 static 선언을 개행으로 구분한다.

```java
public class Lotto {

    private static final int MIN_NUMBER = 1;
    private static final int MAX_NUMBER = 45;
    
    private final List<Integer> numbers;
}
```

### Record

- record의 필드는 모두 개행으로 구분한다.
- 바디가 없는 경우 개행을 추가하지 않는다.

```java
public record MemberResponse(
    String name
) {

```

```java
public record MemberResponse(
    String name,
    int age
) {

    // 코드 작성 시작 라인
}
```

### Method

- 모든 파라미터 변수와 지역변수에 final 키워드를 작성한다.
- 파라미터 변수는 모두 개행으로 구분한다.

```java
public void method(
    final String name,
    final int age
) {
    final String message = name + "은(는) " + age + "세";
    // ...
}
```

### 조건문

- 조건문은 조건식 또는 메서드만 가능하다.
    - 지역변수에 boolean 필드를 추출하지 않는다.

```java
// 가능하다.
if (age < 20) {
    System.out.println("성인이 아닙니다.");
}
```

```java
// 가능하다.
if (isAdult(age)) {
    System.out.println("성인이 아닙니다.");
}

private boolean isAdult(int age) {
    return age < 20;
}
```

```java
// 하지 않는다.
boolean isAdult = (age < 20);
if (isAdult) {
    System.out.println("성인이 아닙니다.");
}
```

### 테스트

- 테스트 메서드명은 `메서드명_테스트케이스`로 작성한다.
- 테스트 메서드 최상단에  `@DisplayName` 어노테이션을 사용한다.
- given, when, then 주석을 사용한다.
- `@Nested`를 사용하여 테스트 메서드를 논리적으로 묶는다.
- `@Autowired` 어노테이션이 붙은 경우 필드 사이 공백을 추가한다.

```java
@DisplayName("테스트 케이스")
@Test
void signup_어쩌구() {
    // given
    
    // when
    
    // then
}
```

```java
class AServiceTest {

    private AService aService;
    
    @Autowired
    private ARepository aRepository;
    
    @Autowired
    private BRepository bRepository;
}
```

## 기타

- Lombok을 사용한다.
    - Lombok 어노테이션은 다른 어노테이션보다 하위에 작성한다.
- DTO 이름은 동사+도메인+Request/Response 구조로 작성한다.
- `@Transactional` 어노테이션은 메서드 레벨에서 작성한다.
- public static, private static, public, private 순서로 작성한다.
    - public과 public 사이에 private는 존재하지 않는다.
- 클래스 내부 메서드는 RCUD 순서로 정렬한다.
- equals는 instanceOf와 getter를 합친 방식을 사용한다.
- 쿼리, 개행이 필요한 문자열은 Text Blocks를 사용한다.