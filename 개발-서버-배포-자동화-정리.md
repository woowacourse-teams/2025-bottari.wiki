
<img width="1703" height="522" alt="image" src="https://github.com/user-attachments/assets/166883d8-90a7-4b08-a170-a30bad84e9a0" />

## 🚀 자동 배포 과정 정리

### 📌 배포 브랜치

- `be/develop` 브랜치에 push 될 때 실행됨

---

### 1️⃣ **Build 단계 (GitHub-hosted runner)**

1. **저장소 체크아웃**
    - 코드 가져오기 (`actions/checkout`)
2. **JDK 21 설치**
    - Temurin 배포판 사용
3. **Gradle 빌드 수행**
    - `./gradlew clean build` 명령으로 JAR 파일 생성
4. **아티팩트 업로드**
    - 생성된 `SNAPSHOT.jar` 파일을 `bottari-jar` 라는 이름으로 업로드

---

### 2️⃣ **Deploy 단계 (self-hosted runner)**

1. **아티팩트 다운로드**
    - `bottari-jar` 이름의 JAR 파일을 `./artifacts` 경로에 다운로드
2. **8080 포트에서 기존 서버 종료**
    - `lsof` 명령으로 8080 포트에서 실행 중인 프로세스 확인 후 `kill -9`
3. **서버 실행**
    - 다운받은 JAR 파일을 `nohup java -jar ...` 명령어로 백그라운드 실행
    - 로그는 `app.log`에 출력