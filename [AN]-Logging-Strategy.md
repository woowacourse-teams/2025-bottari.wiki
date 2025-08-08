# 📊 Bottari 로깅 전략

## 개요
`Bottari` 앱의 로그 시스템은 다음 세 가지 목적을 달성하기 위해 설계되었습니다.

- **디버깅**: 개발 중 발생하는 오류 및 흐름 추적
- **크래시 리포트**: 사용자 환경에서 발생한 치명적인 예외 수집
- **이벤트 분석**: 사용자 행동 데이터 기반의 개선 포인트 발굴

<br>

## 구조 요약

### 디버그 vs 릴리즈 처리

| 환경 | 콘솔 출력 | Analytics | Crashlytics |
|------|-----------|-----------|-------------|
| Debug | ✅ | ❌ | ❌ |
| Release | ❌ | ✅ | ✅ |

<br>

### LogLevel

| Level     | Priority | Analytics | Crashlytics | 설명                            |
|-----------|----------|-----------|-------------|----------------------------------|
| UI        | DEBUG    | ✅         | ❌           | UI 이벤트 추적용                  |
| DATA      | DEBUG    | ❌         | ❌           | 데이터 처리 관련 로깅             |
| NETWORK   | DEBUG    | ❌         | ❌           | 네트워크 요청/응답 로깅          |
| GLOBAL    | INFO     | ❌         | ✅           | 전역 이벤트 (Log Only)                     |
| ERROR     | ERROR    | ❌         | ✅           | 예외/에러 상황                     |
| DEBUG     | VERBOSE  | ❌         | ❌           | 디버깅 용도                        |
| LIFECYCLE | INFO     | ❌         | ❌           | 생명주기 추적용                   |
| UNKNOWN   | VERBOSE  | ❌         | ❌           | 태그 미일치 시 기본 레벨           |

---

## Analytics 이벤트 분류

`BottariLogger`를 통해 이벤트를 전송할 때, 반드시 정의된 파라미터를 포함해야 합니다.

<br>

### 공통 이벤트

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `SCREEN_ENTER` | 화면 진입 | `screen`: 진입한 화면명 |
| `SCREEN_EXIT` | 화면 퇴장 | `screen`: 퇴장한 화면명<br>`stay_duration`: 머문 시간(초 단위) |
| `CLICK` | 클릭 | `target`: 클릭 대상명<br>`screen`: 클릭 발생 화면명 |

<br>

### 개인 보따리 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `PERSONAL_BOTTARI_CREATE` | 개인 보따리 생성 | `bottari_id`: 생성된 보따리 고유 ID<br>`bottari_title`: 보따리 제목 |
| `PERSONAL_BOTTARI_DELETE` | 개인 보따리 삭제 | `bottari_id`: 삭제된 보따리 고유 ID<br>`bottari_title`: 삭제된 보따리 제목 |
| `PERSONAL_BOTTARI_TITLE_EDIT` | 보따리 제목 변경 | `bottari_id`: 보따리 고유 ID<br>`old_title`: 변경 전 제목<br>`new_title`: 변경 후 제목 |
| `PERSONAL_BOTTARI_ITEM_EDIT` | 보따리 아이템 편집 | `bottari_id`: 보따리 고유 ID<br>`old_items`: 변경 전 아이템 목록<br>`new_items`: 변경 후 아이템 목록 |

<br>

### 체크리스트 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `CHECKLIST_COMPLETE` | 체크리스트 완료 | `bottari_id`: 보따리 고유 ID<br>`completed_item_count`: 완료된 항목 개수 |

<br>

### 모두의 보따리(템플릿) 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `TEMPLATE_SEARCH` | 템플릿 검색 | `query`: 검색어<br>`result_count`: 검색 결과 개수 |
| `TEMPLATE_SCROLL` | 템플릿 스크롤 | `page`: 스크롤된 페이지 번호 |
| `TEMPLATE_TAKE` | 템플릿 선택 | `template_id`: 템플릿 고유 ID<br>`template_title`: 템플릿 제목<br>`template_items`: 아이템 목록 |
| `TEMPLATE_UPLOAD` | 템플릿 업로드 | `template_id`: 템플릿 고유 ID<br>`template_title`: 템플릿 제목<br>`template_items`: 아이템 목록 |
| `TEMPLATE_DELETE` | 템플릿 삭제 | `template_id`: 템플릿 고유 ID<br>`template_title`: 템플릿 제목<br>`template_items`: 아이템 목록 |
| `TEMPLATE_REPORT` | 템플릿 신고 | `template_id`: 템플릿 고유 ID<br>`report_reason`: 신고 사유 |

<br>

### 프로필 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `NICKNAME_EDIT` | 닉네임 변경 | `old_nickname`: 변경 전 닉네임<br>`new_nickname`: 변경 후 닉네임 |

<br>

### 알람 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `ALARM_CREATE` | 알람 생성 | `alarm_id`: 알람 고유 ID<br>`alarm_info`: 알람 상세 정보 |
| `ALARM_EDIT` | 알람 편집 | `alarm_id`: 알람 고유 ID<br>`old_alarm_info`: 변경 전 알람 정보<br>`new_alarm_info`: 변경 후 알람 정보 |
| `ALARM_ACTIVE` | 알람 활성화 | `alarm_id`: 알람 고유 ID |
| `ALARM_INACTIVE` | 알람 비활성화 | `alarm_id`: 알람 고유 ID |

<br>

### 푸시 알림 관련

| 이벤트 타입 | 설명 | 필수 파라미터 |
|-------------|------|---------------|
| `NOTIFICATION_CREATE` | 푸시 알림 생성 | `notification_id`: 알림 고유 ID<br>`time`: 알림 생성 시간 |
| `NOTIFICATION_CLICK` | 푸시 알림 클릭 | `notification_id`: 알림 고유 ID<br>`time`: 알림 클릭 시간 |

---