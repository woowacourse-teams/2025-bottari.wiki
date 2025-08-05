## 1. Issue & PR Title

```bash
[AN/BE/ALL] 이슈/PR 타이틀 
```

<br>

## 2. Merge Commit Title

```bash
[AN/BE/ALL] Default Title
```
> 기존 `Merge Commit` 메시지 앞에 [AN/BE/ALL] 태그 추가

<br>

## 3. Git 브랜치 전략

### 3.1. 브랜치 전략 구조

팀의 협업 효율성과 코드 안정성 확보를 위한 브랜치 전략

| 브랜치 | 역할 | 관리 원칙 |
|--------|------|------------|
| `main` | 운영 환경 배포 | - 배포 가능한 **안정된 코드**만 유지<br>- 직접 커밋 금지<br>- `develop` 브랜치에서만 머지 |
| `develop` | 개발 통합 | - 모든 기능 브랜치의 **통합 코드**가 모이는 브랜치<br>- `feature/*` 브랜치에서 작업 후 머지 |
| `feature/*` | 개별 기능 개발 (`ex: feature/login`) | - `develop`에서 분기<br>- **기능 단위**로 생성 및 작업 |
| `hotfix/*` | 긴급 버그 수정 | - `main`에서 분기<br>- 수정 후 `main`과 `develop`에 동시 머지 |

### 3.2. 머지 전략

브랜치 간 머지는 다음 기준을 따릅니다.

| 브랜치 흐름 | 머지 방식 | 이유 |
|-------------|-----------|------|
| `feature/*` → `develop` | **Squash Merge** | - 여러 커밋을 하나의 **논리적 커밋**으로 통합<br>- `develop` 히스토리를 단순화하여 가독성 향상 |
| `develop` → `main` | **Merge Commit** | - 전체 변경사항을 **하나의 머지 커밋**으로 기록<br>- 특정 릴리즈 기능을 쉽게 추적 |
| `hotfix/*` → `main` | **Merge Commit** | - 긴급 패치 내용을 명확히 기록 |

### 3.3. 일반적인 개발 흐름

<img width="684" height="444" alt="image" src="https://github.com/user-attachments/assets/8af9a8ca-905e-416b-b570-95fb1385dfa0" />

1. **기능 개발 브랜치 생성**
    ```bash
    git checkout develop
    git pull
    git checkout -b feature/#123-login
    ```

2. **기능 개발 및 커밋**
    - 여러 차례 커밋하며 기능 구현

3. **PR 생성 및 코드 리뷰**
    - `feature/*` → `develop` 으로 PR 생성
    - 코드 리뷰 후 **Squash Merge**

4. **릴리즈 준비**
    - 충분한 기능이 누적되면 `develop` → `main` 으로 PR 생성
    - **Merge Commit** 방식으로 머지
    - 커밋 메시지 예: `[BE] Release v1.0.0`

5. **운영 배포 및 태그**
    - `main` 브랜치 코드를 운영 환경에 배포
    - 릴리즈 버전에 맞게 태그 추가 (`v1.0.1` 등)

---

## 4. Git 커밋 메시지 컨벤션

### 4.1. 타입 가이드

| 타입 | 설명 |
| --- | --- |
| `feat` | 새로운 기능 구현 |
| `fix` | 버그 수정 |
| `refactor` | 코드 구조 개선 (기능 변화 없음) |
| `build` | 의존성 파일 수정 (`build.gradle`, `package.json` 등) |
| `docs` | 문서 작업 |
| `chore` | 설정 파일 등 변경 (`.gitignore`, `.yml` 등) |
| `test` | 테스트 코드만 추가/수정 |
| `style` | 코드 포맷 관련 수정 (주석, 공백 등) |
| `init` | 프로젝트 초기 세팅 |
| `deploy` | 프로젝트 배포 관련 |

> `build`와 `chore`는 의존성 변경 여부에 따라 구분  
> 의존성 추가/삭제는 `build`, 단순 설정 변경은 `chore`

<br>

### 4.2. Title 작성 규칙

```bash
feat: 작업 제목
```

- prefix는 영소문자로 작성
- `:`와 prefix는 붙이고, 뒤에는 한 칸 띄우기
- 작업 제목
    - 20자 이내
    - 작업 목적을 명확히
    - 명사형 마무리, `.` 생략, 동사형 지양

<br>

### 4.3. Description 작성 규칙

```bash
feat: 로그인 화면 UI 구성

디자이너 피드백을 반영하여 로그인 화면의 레이아웃과 색상을 수정했습니다.
- EditText 테두리 스타일 수정
- 로그인 버튼 색상 및 위치 변경
- 비밀번호 표시 토글 기능 추가
```

- 언제 작성?
    - 커밋 범위가 크거나 title로 부족한 설명인 경우
- 형식
    - 한 줄에 80자 초과하지 않도록 줄바꿈
    - 작업한 내용보다 **작업한 이유**에 집중

<br>

## 5. 롤백 대응 전략

문제가 되는 커밋은 `revert`를 사용해 롤백합니다.

```bash
git revert <commit_hash>
```

> `reset`은 히스토리 삭제 및 `--force` 푸시가 필요하므로 ❌ 사용하지 않음