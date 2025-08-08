# 📊 Bottari 로깅 전략 (Logging Strategy)

## 개요
`Bottari` 앱의 로그 시스템은 다음 세 가지 목적을 달성하기 위해 설계되었습니다:

- **디버깅**: 개발 중 발생하는 오류 및 흐름 추적
- **크래시 리포트**: 사용자 환경에서 발생한 치명적인 예외 수집
- **이벤트 분석**: 사용자 행동 데이터 기반의 개선 포인트 발굴

<br>

## 구성

## 구조 요약


### LogLevel

| Level     | Priority | Analytics | Crashlytics | 설명                            |
|-----------|----------|-----------|-------------|----------------------------------|
| UI        | DEBUG    | ✅         | ❌           | UI 이벤트 추적용                  |
| DATA      | DEBUG    | ❌         | ❌           | 데이터 처리 관련 로깅             |
| NETWORK   | DEBUG    | ❌         | ❌           | 네트워크 요청/응답 로깅          |
| GLOBAL    | INFO     | ❌         | ✅           | 전역 이벤트                       |
| ERROR     | ERROR    | ❌         | ✅           | 예외/에러 상황                     |
| DEBUG     | VERBOSE  | ❌         | ❌           | 디버깅 용도                        |
| LIFECYCLE | INFO     | ❌         | ❌           | 생명주기 추적용                   |
| UNKNOWN   | VERBOSE  | ❌         | ❌           | 태그 미일치 시 기본 레벨           |

---

### Analytics 이벤트 분류

```markdown
## 📱 화면 조회 (screen_view)
- screen_home
- screen_bottari_detail
- screen_checklist_edit
- screen_market_main
- screen_profile_settings

## 🎯 버튼 클릭 (click)
- click_bottari_start
- click_checklist_add_item
- click_market_apply
- click_profile_logout
- click_common_back

## 🧩 기능 수행 (action)
- action_create_bottari
- action_delete_bottari
- action_complete_checklist
- action_submit_market_form
- action_login_success

## ⚠️ 에러 이벤트 (error)
- error_network_timeout
- error_invalid_input
- error_unexpected_crash

## 🏁 앱 전역 이벤트 (global)
- app_launch
- app_terminate
- app_update_installed
```

---

## 로깅 사용 예시

```kotlin
// UI 로그
BottariLogger.ui("checklist", "체크리스트 추가 버튼 클릭됨")

// DATA 로그
BottariLogger.data("market", "상품 목록 API 요청 완료")

// ERROR 로그
BottariLogger.error("auth", "토큰 만료로 로그인 실패")

// GLOBAL 로그
BottariLogger.global("app", "앱 최초 실행")
```

---

## 개발 가이드

- `BottariLogger`는 항상 **모듈에 의존성 주입하여 사용**
- 로그 메세지는 되도록 **한글 + 도메인 중심**으로 작성
- 화면/기능별 태그 정리를 유지하여 **필터링 용이성** 확보
