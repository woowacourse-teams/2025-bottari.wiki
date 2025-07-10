## 📑 목차

- [문법 및 스타일 규칙](#문법-및-스타일-규칙)
  - [Custom Accessor vs Function](#custom-accessor-vs-function)
  - [Lambda](#lambda)
  - [파라미터 개행](#파라미터-개행)
  - [if / when 문 스타일](#if--when-문-스타일)

- [네이밍 규칙](#네이밍-규칙)
  - [패키지명](#패키지명)
  - [LiveData](#livedata)
  - [함수 명명](#함수-명명)
  - [Listener 명명](#listener-명명)

- [아키텍처 관련](#아키텍처-관련)
  - [ViewModel](#viewmodel)
  - [Event](#event)
  - [UseCase](#usecase)
  - [Model Mapping](#model-mapping)

<br>

---

## 문법 및 스타일 규칙

### Custom Accessor vs Function

- **Function**: 특정 **행동**을 수행할 때
- **Custom Accessor**: 객체의 **상태나 값**을 가져올 때

### Lambda

- `invoke()`는 **nullable이 아닌 경우 생략** 가능

```kotlin
val foo: () -> Unit
val bar: (() -> Unit)?

foo()           // O
foo.invoke()    // X
bar?.invoke()   // O
```

### 파라미터 개행

- 생성자나 함수에서 **2개 이상의 파라미터**는 줄바꿈 처리

```kotlin
fun createUser(
    name: String,
    age: Int,
    email: String
) { ... }
```

### if / when 문 스타일

#### if 문
- 한 줄로 작성 가능하면 중괄호 생략

```kotlin
if (isLoggedIn) showProfile()
```

#### when 문
- 여러 조건일 경우 블록 줄바꿈

```kotlin
when (state) {
    State.Loading -> showLoading()
    State.Error,
    State.NetworkError -> {
        showError()
        logCrash()
    }
}
```

<br>

---

## 네이밍 규칙

### 패키지명

- **소문자만 사용**
- `_` 사용 금지
- 단어 조합 시 `camelCase` 사용

### LiveData

- XML에서 이벤트로 사용하는 경우 `xxxEvent` 명명

### 함수 명명

| 용도 | 명명 규칙 |
|------|-----------|
| ViewModel observe 등록 | `setupXXX()` |
| 서버 데이터 조회 | `fetchXXX()` |
| 서버 데이터 저장 | `saveXXX()` |
| 단일 값 반환 | `getXXX()` |
| 객체 검색 | `findXXX()` |

- 복수형은 `s`를 붙여 명확히 표현  
  예: `getBrands()` (O), `getBrandList()` (X)

#### enum 매핑 예시

```kotlin
enum class Color {
    RED, BLUE, GREEN;

    fun find(rawColor: String): Color = when (rawColor) {
        "red" -> RED
        "blue" -> BLUE
        "green" -> GREEN
        else -> error("invalid color: $rawColor")
    }
}
```

### Listener 명명

- 함수 1개: `fun interface OnXXXListener`  
- 함수 2개 이상: `interface XXXListener`

#### 메서드 이름

| 형식 | 사용 상황 |
|------|-----------|
| `on[명사][동사]()` | 이벤트 주체가 listener일 때 |
| `on[명사][동사과거형]()` | 이벤트 발생 후 통보할 때 |

예시: `onItemClick()`, `onUploadFinished()`

<br>

---

## 아키텍처 관련

### ViewModel

- `SavedStateHandle`은 생성자 첫 번째 위치에 배치

```kotlin
class XxxViewModel(
    savedStateHandle: SavedStateHandle,
    private val getFooUseCase: GetFooUseCase,
) : ViewModel()
```

### Event

- 이벤트는 `{행위}-{대상}-{결과}` 형식 사용

```kotlin
object ShowCarInfo : Event()         // 행위: Show, 대상: CarInfo
object UploadImageSuccess : Event()  // 행위: Upload, 대상: Image, 결과: Success
```

### UseCase

- **하나의 기능만 담당**
- 클래스 명명: `XxxUseCase`

#### 리스트 반환 시

- 클래스명: `GetXXXListUseCase`
- 함수명: `getXXXs()`

> 클래스명에 `List`를 포함해 혼동 방지

### Model Mapping

각 레이어별 모델 정의 및 변환 함수 작성

#### Domain

```kotlin
data class User()
```

#### Presentation

```kotlin
data class UserUiModel()

fun User.toUiModel(): UserUiModel
fun UserUiModel.toDomain(): User
```

#### Data

##### Remote

```kotlin
data class UserRequest()

fun UserResponse.toDomain(): User
fun User.toRequest(): UserRequest
```

##### Local

```kotlin
data class UserPref()

fun UserPref.toDomain(): User
fun User.toPref(): UserPref
```