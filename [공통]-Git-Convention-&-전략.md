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

### 3.1 브랜치명 규칙

| 브랜치명 | 설명 | 예시 |
| --- | --- | --- |
| `main` | 운영 환경 | `main` |
| `develop` | 개발 환경<br>`main`에서 나와 `main`으로 **Squash & Merge** | `develop` |
| `feat/#{이슈번호}-title` | 이슈 단위 기능 개발 브랜치<br>`develop`에서 나와 `develop`으로 **Merge Commit** | `feat/#12-create-bottari` |
| `hotfix/#{이슈번호}-title` | 긴급 수정 브랜치<br>`develop`에서 나와 `develop`으로 **Merge Commit**<br>이후 바로 `main`에도 반영 | `hotfix/#12-create-bottari` |

<br>

## 4. Git 브랜치 합병 전략

- 기본 흐름
    ```bash
    feat/#{이슈번호}-title → develop : Merge Commit
    develop → main : Squash And Merge
    ```

- PR 보내기 전 `develop` 브랜치 기준으로 rebase 수행
    ```bash
    git fetch develop
    git pull origin develop
    git rebase develop
    ```
- PR merge 시 규칙
    - **[feat → develop]** : `Merge Commit`
    - **[develop → main]** : `Squash and Merge`

<br>

## 5. Git 커밋 메시지 컨벤션

### 5.1 타입 가이드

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

### 5.2 Title 작성 규칙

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

### 5.3 Description 작성 규칙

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

## 6. 롤백 대응 전략

문제가 되는 커밋은 `revert`를 사용해 롤백합니다.

```bash
git revert <commit_hash>
```

> `reset`은 히스토리 삭제 및 `--force` 푸시가 필요하므로 ❌ 사용하지 않음