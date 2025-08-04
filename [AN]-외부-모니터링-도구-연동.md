# 🔔 Firebase Crashlytics -> Discord Webhook 연동

현재 저희 팀은 `Discord`를 주요 커뮤니케이션 채널로 사용하고 있습니다.<br>하지만 Firebase의 기본 통합 기능에서는 `Discord`를 지원하지 않기 때문에 알림 전송을 위한 별도의 방식이 필요했습니다.

그래서 `Firebase Crashlytics`의 경고 메일을 `Google Apps Script`를 통해 파싱하고 원하는 정보를 `Discord Webhook`으로 전달하는 방식으로 시스템을 구성했습니다.

> Google Apps Script와 Firebase Cloud Functions 중 고민하였으나, Firebase의 무료 요금제에서는 Cloud Functions 호출 수와 실행 시간에 제한이 있어 요금 초과 가능성이 존재합니다. 반면, Google Apps Script는 일정 수준의 자동화 작업에 대해 무료로 제공되며, Gmail 접근과 정기 실행(시간 기반 트리거) 설정이 간편하다는 장점이 있습니다. 이러한 이유로 Google Apps Script를 선택하게 되었습니다.

---

### ✅ 전체 동작 흐름

```mermaid
sequenceDiagram
    participant 앱
    participant Firebase Crashlytics
    participant Gmail
    participant Google Apps Script
    participant Discord

    앱->>Firebase Crashlytics: Crash 발생 보고
    Firebase Crashlytics-->>Gmail: Crash 알림 메일 발송
    Note right of Gmail: 메일 도착 (HTML 기반)
    
    Google Apps Script->>Gmail: 메일 목록 검색 (조건 필터링)
    loop 읽지 않은 메일 순회<br>(시간 기반 트리거)
        Google Apps Script->>Gmail: 메일 본문 가져오기
        Google Apps Script->>Google Apps Script: HTML 파싱
        Google Apps Script->>Discord: Webhook으로 메시지 전송
        Google Apps Script->>Gmail: 메일 읽음 처리
    end
```

### 🛠 Google Apps Script
<details>
<summary>코드 보기</summary>

```gs
const DISCORD_WEBHOOK_URL = 'https://discord.com/api/webhooks/...';

function extractCrashInfoFromHtml(html) {
  let alarmInfo = null;
  let packageInfo = null;
  let exceptionMessage = null;
  let issueUrl = null;

  try {
    alarmInfo = extractTextBetween(html, /<h2[^>]*>(.*?)<\/h2>/);
    if (!alarmInfo) Logger.log("⚠️ 알람 정보 추출 실패");
  } catch (e) {
    Logger.log(`❌ 패키지 정보 추출 중 오류: ${e.message}`);
  }

  try {
    packageInfo = extractTextBetween(html, /<tr[^>]*>\s*<td[^>]*>\s*<div[^>]*>(.*?)<\/div>/);

    if (!packageInfo) {
      Logger.log("⚠️ 패키지 정보 추출 실패");
      return;
    }

    const startIndex = packageInfo.indexOf("com");
    if (startIndex == -1) return;

    packageInfo = packageInfo.substring(startIndex);
  } catch (e) {
    Logger.log(`❌ 패키지 정보 추출 중 예외 발생: ${e.message}`);
  }

  try {
    exceptionMessage = extractTextBetween(html, /<div[^>]*>\s*(java\.lang\.[\s\S]*?)<\/div>/);
    if (!exceptionMessage) Logger.log("⚠️ 예외 메시지 추출 실패");
  } catch (e) {
    Logger.log(`❌ 예외 메시지 추출 중 오류: ${e.message}`);
  }

  try {
    issueUrl = extractHrefFromAnchor(html);
    if (!issueUrl) Logger.log("⚠️ 링크 추출 실패");
  } catch (e) {
    Logger.log(`❌ 링크 추출 중 오류: ${e.message}`);
  }

  return {
    alarmInfo,
    packageInfo,
    exceptionMessage,
    issueUrl
  };
}

function extractTextBetween(html, regex) {
  const match = html.match(regex);
  return match ? stripHtml(match[1].trim()) : null;
}

function extractHrefFromAnchor(html) {
  let match = html.match(/<a [^>]*href="([^"]+)"[^>]*>문제 세부정보 보기<\/a>/);
  if (match) return match[1];

  match = html.match(/<a [^>]*href="([^"]+)"[^>]*>Crashlytics 대시보드 보기<\/a>/);
  return match ? match[1] : null;
}

function stripHtml(html) {
  return html.replace(/<[^>]+>/g, '').replace(/\s+/g, ' ').trim();
}

function checkCrashlyticsEmailAndSendToDiscord() {
  const threads = GmailApp.search('from:firebase-noreply@google.com subject:com.bottari.bottari newer_than:1d');
  Logger.log(`📬 스레드 개수: ${threads.length}`);

  let hookSentCount = 0;

  threads.forEach(thread => {
    const messages = thread.getMessages();
    messages.forEach(message => {
      if (message.isUnread()) {
        try {
          const html = message.getBody();
          const messageId = message.getId();
          const gmailLink = `https://mail.google.com/mail/u/0/#inbox/${messageId}`;

          const {
            alarmInfo,
            packageInfo,
            exceptionMessage,
            issueUrl
          } = extractCrashInfoFromHtml(html);

          const payload = {
            content: null,
            username: "Bottari-Crashlytics-Hook",
            avatar_url: "https://firebase.google.com/static/images/brand-guidelines/logo-logomark.png",
            embeds: [
              {
                title: "🚨 Firebase Crashlytics 경고",
                description: "Crashlytics 알림이 전송되었습니다.",
                color: 0x58C0FF,
                fields: [
                  { name: "📌 알람 정보", value: alarmInfo || "알 수 없음" },
                  { name: "📦 패키지 정보", value: packageInfo || "알 수 없음" },
                  { name: "💥 예외 메시지", value: exceptionMessage || "알 수 없음" },
                  { name: "🔗 문제 링크", value: issueUrl ? `[Firebase Console에서 보기](${issueUrl})` : "링크 없음" }
                ]
              }
            ]
          };

          const options = {
            method: 'post',
            contentType: 'application/json',
            payload: JSON.stringify(payload)
          };

          UrlFetchApp.fetch(DISCORD_WEBHOOK_URL, options);
          message.markRead();
          hookSentCount++;
          Logger.log(`✅ Discord 전송 완료 - 예외: ${exceptionMessage}`);
        } catch (e) {
          Logger.log(`❌ Discord 전송 실패 - 오류 메시지: ${e.message}`);
          Logger.log(e.stack);
        }
      }
    });
  });

  Logger.log(`📤 전송된 Discord 훅 개수: ${hookSentCount}`);
}
```

</div>
</details>

<br>

### 📦 Discord Webhook 전송 형식 예시
```json
{
  "username": "Bottari-Crashlytics-Hook",
  "embeds": [
    {
      "title": "🚨 Firebase Crashlytics 경고",
      "description": "Crashlytics 알림이 전송되었습니다.",
      "fields": [
        { "name": "📌 클래스 정보", "value": "com.bottari.bottari.SomeActivity" },
        { "name": "📦 패키지 정보", "value": "주의: com.bottari.bottari.debug 1.0-dev에서 새로운 심각한 문제가" },
        { "name": "💥 예외 메시지", "value": "java.lang.NullPointerException: Attempt to invoke..." },
        { "name": "🔗 문제 링크", "value": "[Firebase Console에서 보기](https://console.firebase.google.com/...)" }
      ]
    }
  ]
}
```

<br>

### 📸 Discord 알림 예시
<img width="599" height="314" alt="image" src="https://github.com/user-attachments/assets/fbc496ee-d9bd-4dcd-8763-73260e688c0d" />
