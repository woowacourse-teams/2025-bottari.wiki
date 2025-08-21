## 역할 생성 및 권한 부여 (CRUD)

```sql
CREATE ROLE exam_role;
GRANT
	INSERT,
	SELECT,
	UPDATE,
	DELETE
ON bottari.* TO exam_role;
```
DROP과 같은 민감한 명령어를 제외한,

`CRUD`에 대한 명령어만 사용 가능한 역할 생성

## 사용자 생성 및 역할 부여

```sql
CREATE USER 'username'@'host' IDENTIFIED BY 'dummy_password!';
GRANT developer TO 'username'@'host'
SET DEFAULT ROLE exam_role TO 'username'@'host'
```

개발 전용 사용자 생성 및 CRUD 권한만 존재하는 역할 부여

## 점검 차 `DROP` 권한 제거 / 확인

```sql
REVOKE DROP
ON bottari.* FROM 'username'@'host';

SHOW GRANTS FOR 'username'@'host';
```

## 개발 간, 반드시 개발자 계정 사용 필요

DB migration / DDL 수정 등의 작업이 필요한 경우, admin 계정 사용.

이 외의 경우에는 반드시 개발자 계정을 사용하여 작업.

개발자용 DB 사용자 계정은 팀 내 문서에 공유되어 있으므로, 이를 확인하여 사용

---

## 적용하지 않았지만, 이외의 방법

### in Oracle

```sql
CREATE OR REPLACE TRIGGER prevent_drop
BEFORE DROP ON DATABASE
BEGIN
  RAISE_APPLICATION_ERROR(-20000, 'DROP 명령어는 허용되지 않습니다.');
END;
/
```

DDL 트리거 설정을 통해

해당 구문(DROP) 실행 시, 에러 발생

**선택하지 않은 이유**<br>
`Oracle`이 아닌, `MySQL`을 사용하고 있기 때문에 해당 방법은 사용 불가

### ProxySQL

**DB 앞단의 방화벽/중계기 역할**

주로, ProxySQL 단독으로 사용하는 EC2 인스턴스를 둔다.

**아키텍처 예시)**
```sql
개발PC ─(SSH 터널)─> 바스천 EC2 ─▶ ProxySQL(6033)
                                     │
                                     ├─▶ RDS Writer (호스트그룹: 10)
                                     └─▶ RDS Reader (호스트그룹: 20)
```

**선택하지 않은 이유**<br>
`ProxySQL`에 대한 학습과 더불어<br>
이를 위한 EC2 인스턴스가 필요해 서버 리소스가 추가로 필요함.