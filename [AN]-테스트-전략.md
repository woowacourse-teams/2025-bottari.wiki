# 🧪 테스트 전략 (Test Strategy)

이 문서는 보따리 Android 프로젝트의 핵심 로직의 신뢰성과 유지보수성을 높이기 위해 정의된 **테스트 전략**입니다.  
테스트는 `Repository`, `UseCase`, `ViewModel`, `Domain Model`에 집중합니다.

<br>

## 🎯 테스트의 목적

- 기능 변경/추가에 따른 회귀 오류 방지
- 핵심 로직에 대한 안정성 보장
- 명확한 동작 정의 및 설계 피드백 확보
- 자동화 기반 빠른 피드백 사이클 구축

<br>

## 🧪 테스트 범위 및 기준

| 테스트 대상    | 목적                                  | 기준 및 예시                                                   |
|----------------|---------------------------------------|----------------------------------------------------------------|
| ViewModel      | 상태 변경, 이벤트 처리, 의존성 연결    | `ChecklistViewModelTest`, 상태 흐름 검증                       |
| UseCase        | 도메인 로직 및 흐름                   | `SyncChecklistUseCaseTest`, 입력/출력 흐름 검증                 |
| Repository     | DataSource 조합, 실패 처리 검증        | `ChecklistRepositoryTest`, Fake 또는 Mock 기반 검증             |
| Domain Model   | 도메인 객체의 기능/동등성/검증 로직 등 | `ChecklistItemTest`, equals/hashCode/validation 등             |

<br>

## ✅ 테스트 코드 작성 범위

### 1. 수정/변경되는 모든 기능
- **코드 한 줄의 변경이라도 동작이 바뀐다면 테스트 코드 작성이 필요합니다.**
- 새로운 파일 추가, 기존 파일에 기능 추가, 동작이 바뀌는 코드 수정 등이 모두 포함됩니다.

### 2. ViewModel에 대한 테스트는 필수
- ViewModel의 로직과 상태 변화는 **단위 테스트로 검증**
- **View는 테스트 대상에서 제외 가능**
  - Android 프레임워크 및 UI 관련 테스트는 비용이 크고 유지보수가 어렵기 때문입니다.
  - View는 ViewModel의 상태(state)를 관찰만 하도록 구성되어야 합니다.

### 3. 기존 코드 변경 시
- 변경된 코드에 영향받는 영역이 있다면 반드시 테스트 작성
- View에 로직이 포함된 경우에는 아래의 방법 중 하나 선택:
  1. **Instrumented Test** 작성
  2. **ViewModel 또는 UseCase로 로직을 분리하고 단위 테스트 작성**

<br>

## ✅ 테스트 작성 원칙

### 📌 테스트 범위

- **수정/변경된 코드의 로직 흐름 중심**
- ViewModel은 상태 및 이벤트 처리 검증
- UseCase는 입출력 검증 및 예외 처리 포함
- Repository는 통합된 데이터 흐름과 실패 케이스 검증

### 📌 명명 규칙

- 함수명은 **영어로 간략하게 어떤 행위에 대한 테스트인지 작성**
- `@DisplayName`을 활용해 **한글로 테스트의 목적을 명시**

```kotlin
@DisplayName("나이는 18세 미만이면 성인이 아니다")
@Test fun isNotAnAdultIfAgeLessThan18() { ... }

@DisplayName("계좌가 유효하지 않으면 인출에 실패한다")
@Test fun failToWithdrawMoneyIfAccountIsInvalid() { ... }

@DisplayName("필수 정보가 없으면 학생 등록에 실패한다")
@Test fun studentIsNotAdmittedIfMandatoryFieldsAreMissing() { ... }
```

<br>

## 🧪 테스트 코드 예시

### ✅ ViewModel 테스트 예시

```kotlin
@DisplayName("아이템 체크 여부를 토글하면 상태가 반영된다")
@Test fun toggleItemCheckUpdatesState() = runTest {
    viewModel.toggleItem(1L)

    val state = viewModel.state.first()
    assertTrue(state.items.find { it.id == 1L }?.isChecked == true)
}
```

### ✅ UseCase 테스트 예시

```kotlin
@DisplayName("서버와 체크리스트 동기화에 성공하면 최신 목록을 반환한다")
@Test fun returnUpdatedListIfChecklistSyncSuccess() = runTest {
    coEvery { repository.sync() } returns listOf(updatedItem)

    val result = useCase.execute()

    assertEquals(listOf(updatedItem), result)
}
```

### ✅ Repository 테스트 예시

```kotlin
@DisplayName("로컬 저장소에서 체크리스트 로드 실패 시, 예외를 반환한다")
@Test fun throwExceptionIfLoadChecklistFails() = runTest {
    every { localDataSource.getChecklist() } throws IOException()

    assertFailsWith<IOException> {
        repository.getChecklist()
    }
}
```

<br>

## 🧩 테스트 도구

| 도구         | 역할                         |
|--------------|------------------------------|
| JUnit5       | 기본 테스트 프레임워크         |
| MockK        | 의존성 모킹                  |
| Kotest  | Matchers 및 Assert 향상 도구  |

<br>

## 🔄 테스트 자동화 및 실행

- **CI 환경에서 모든 테스트 자동 실행**
- 실패 테스트 발생 시 Discord 알림 전송 (미구현)


