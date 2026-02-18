## 목적
Private Subnet에 위치한 DB 서버(PostgreSQL)에서 DB 백업 파일을 생성하고,   
네트워크 접근이 가능한 App 서버를 경유하여 로컬 환경으로 백업 파일을 안전하게 이동하는 전체 절차를 정리한다.

## 인프라 환경 구조
```
[Local]
      |
      | SSH (Public IP)
      v
[App Server]  (Public Subnet, Public IP 존재)
      |
      | SSH (Private IP)
      v
[DB Server]   (Private Subnet, Private IP only)
```

### 네트워크 특징
- DB 서버: Private Subnet (직접 외부 접근 불가)
- App 서버: Public Subnet (외부 SSH 접근 가능)
- DB → Local 직접 접근 안됨. **DB → App → Local** 중계 방식 필요

## 과정
### 1. DB 백업 생성
```
pg_dump -U postgres -d mydb > mydb.sql
```

- DB 서버에서 실행

### 2. DB 서버 → App 서버 파일 전송
- App 서버에서 실행
```
scp root@<DB_PRIVATE_IP>:/var/lib/postgresql/mydb.sql /home/ubuntu/mydb.sql
```

#### 의미
- `root@DB_PRIVATE_IP` : DB 서버 접속 계정
- `:/var/lib/postgresql/...` : DB 서버 기준 파일 경로
- `/home/ubuntu/...` : App 서버 저장 위치

### 4. App 서버 → Local 파일 전송
- 로컬(Mac)에서 실행
```
scp ubuntu@<APP_PUBLIC_IP>:/home/ubuntu/mydb.sql ~/Downloads/
```