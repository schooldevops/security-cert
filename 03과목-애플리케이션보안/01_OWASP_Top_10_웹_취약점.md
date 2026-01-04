# 01. OWASP Top 10 웹 취약점

## 📋 개요

OWASP(Open Web Application Security Project) Top 10은 웹 애플리케이션에서 가장 중요한 보안 위험을 정리한 목록입니다. 2021년 최신 버전을 기준으로 각 취약점의 원리와 대응 방안을 학습합니다.

## 📚 상세 내용

### 1. OWASP Top 10 2021 목록

```mermaid
graph TB
    OWASP[OWASP Top 10 2021]
    
    OWASP --> A01[A01: Broken Access Control<br/>접근 제어 실패]
    OWASP --> A02[A02: Cryptographic Failures<br/>암호화 실패]
    OWASP --> A03[A03: Injection<br/>인젝션]
    OWASP --> A04[A04: Insecure Design<br/>안전하지 않은 설계]
    OWASP --> A05[A05: Security Misconfiguration<br/>보안 설정 오류]
    OWASP --> A06[A06: Vulnerable Components<br/>취약한 구성요소]
    OWASP --> A07[A07: Authentication Failures<br/>인증 실패]
    OWASP --> A08[A08: Software/Data Integrity<br/>무결성 실패]
    OWASP --> A09[A09: Logging Failures<br/>로깅 실패]
    OWASP --> A10[A10: SSRF<br/>서버측 요청 위조]
    
    style A01 fill:#ffcdd2
    style A02 fill:#f8bbd0
    style A03 fill:#e1bee7
```

### 2. A01: Broken Access Control (접근 제어 실패)

**취약점 설명**:
사용자가 권한 밖의 작업을 수행할 수 있는 취약점

**공격 시나리오**:
```mermaid
sequenceDiagram
    participant U as 일반 사용자
    participant A as 웹 애플리케이션
    participant D as 데이터베이스
    
    U->>A: GET /admin/users
    Note over A: 권한 검증 없음!
    A->>D: SELECT * FROM users
    D->>A: 모든 사용자 정보
    A->>U: 관리자 페이지 표시
    
    Note over U: 권한 없는 접근 성공
```

**취약한 코드**:
```php
// 취약한 코드 - URL만으로 접근 가능
<?php
// /admin/users.php
$users = mysqli_query($conn, "SELECT * FROM users");
while($row = mysqli_fetch_array($users)) {
    echo $row['username'] . " - " . $row['email'];
}
?>
```

**안전한 코드**:
```php
// 안전한 코드 - 권한 검증
<?php
session_start();
if(!isset($_SESSION['user_role']) || $_SESSION['user_role'] != 'admin') {
    http_response_code(403);
    die("Access Denied");
}

$users = mysqli_query($conn, "SELECT * FROM users");
while($row = mysqli_fetch_array($users)) {
    echo htmlspecialchars($row['username']) . " - " . htmlspecialchars($row['email']);
}
?>
```

### 3. A02: Cryptographic Failures (암호화 실패)

**주요 문제**:
- 평문으로 민감 데이터 전송
- 약한 암호화 알고리즘 사용 (MD5, SHA1)
- 하드코딩된 암호화 키

**안전한 암호화**:
```python
# 비밀번호 해싱 (bcrypt 사용)
import bcrypt

# 비밀번호 저장
password = "user_password"
hashed = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())

# 비밀번호 검증
if bcrypt.checkpw(password.encode('utf-8'), hashed):
    print("Password match")
```

### 4. A03: Injection (인젝션)

**SQL Injection 예시**:
```mermaid
flowchart LR
    Input["사용자 입력<br/>admin' OR '1'='1"] --> Query["SQL 쿼리 생성<br/>SELECT * FROM users<br/>WHERE username='admin'<br/>OR '1'='1'"]
    Query --> Result["모든 사용자 조회<br/>인증 우회"]
    
    style Input fill:#ffcdd2
    style Result fill:#ffcdd2
```

**방어 기법**:
```java
// Prepared Statement 사용
String query = "SELECT * FROM users WHERE username = ? AND password = ?";
PreparedStatement pstmt = conn.prepareStatement(query);
pstmt.setString(1, username);
pstmt.setString(2, password);
ResultSet rs = pstmt.executeQuery();
```

### 5. A04: Insecure Design (안전하지 않은 설계)

**보안 설계 원칙**:

```mermaid
graph TB
    SD[Secure Design]
    
    SD --> P1[최소 권한 원칙<br/>Least Privilege]
    SD --> P2[심층 방어<br/>Defense in Depth]
    SD --> P3[실패 시 안전<br/>Fail Secure]
    SD --> P4[완전한 중재<br/>Complete Mediation]
    SD --> P5[공개된 설계<br/>Open Design]
    
    style SD fill:#c8e6c9
```

### 6. A05: Security Misconfiguration (보안 설정 오류)

**일반적인 오류**:
- 기본 계정/비밀번호 사용
- 불필요한 기능 활성화
- 에러 메시지에 민감 정보 노출
- 최신 보안 패치 미적용

**보안 강화 체크리스트**:
```bash
# Apache 보안 설정
# /etc/apache2/conf-available/security.conf

# 서버 정보 숨기기
ServerTokens Prod
ServerSignature Off

# 디렉토리 리스팅 비활성화
Options -Indexes

# HTTP 메소드 제한
<LimitExcept GET POST>
    deny from all
</LimitExcept>

# 보안 헤더 추가
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection "1; mode=block"
```

### 7. A07: Identification and Authentication Failures

**약한 인증 메커니즘**:
```mermaid
flowchart TD
    Start[로그인 시도] --> Check{인증 방식}
    Check -->|약한 비밀번호| Weak[취약<br/>123456, password]
    Check -->|Brute Force 방어 없음| BF[무제한 시도 가능]
    Check -->|세션 관리 취약| Session[세션 고정/하이재킹]
    
    Weak --> Attack[공격 성공]
    BF --> Attack
    Session --> Attack
    
    style Weak fill:#ffcdd2
    style BF fill:#ffcdd2
    style Session fill:#ffcdd2
    style Attack fill:#ffcdd2
```

**강력한 인증**:
```python
# Flask 예시 - 로그인 시도 제한
from flask import Flask, request, session
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)
limiter = Limiter(app, key_func=get_remote_address)

@app.route('/login', methods=['POST'])
@limiter.limit("5 per minute")  # 1분에 5회 제한
def login():
    username = request.form['username']
    password = request.form['password']
    
    # 비밀번호 검증
    if verify_password(username, password):
        session['user'] = username
        return "Login successful"
    else:
        return "Invalid credentials", 401
```

### 8. A10: Server-Side Request Forgery (SSRF)

**SSRF 공격**:
```mermaid
sequenceDiagram
    participant A as 공격자
    participant W as 웹 서버
    participant I as 내부 서버<br/>(192.168.1.100)
    
    A->>W: GET /fetch?url=http://192.168.1.100/admin
    W->>I: HTTP Request
    I->>W: 내부 정보 응답
    W->>A: 내부 정보 노출
    
    Note over A,I: 내부 네트워크 접근 성공
```

**방어 코드**:
```python
# SSRF 방어
import requests
from urllib.parse import urlparse

ALLOWED_DOMAINS = ['api.example.com', 'cdn.example.com']

def fetch_url(url):
    parsed = urlparse(url)
    
    # 프로토콜 검증
    if parsed.scheme not in ['http', 'https']:
        raise ValueError("Invalid protocol")
    
    # 도메인 화이트리스트 검증
    if parsed.hostname not in ALLOWED_DOMAINS:
        raise ValueError("Domain not allowed")
    
    # 내부 IP 차단
    if parsed.hostname.startswith('192.168.') or \
       parsed.hostname.startswith('10.') or \
       parsed.hostname == 'localhost':
        raise ValueError("Internal IP not allowed")
    
    return requests.get(url, timeout=5)
```

## 🔗 출처 및 참고자료

1. **OWASP 공식 문서**:
   - [OWASP Top 10 2021](https://owasp.org/Top10/)
   - [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

2. **학습 플랫폼**:
   - [OWASP WebGoat](https://owasp.org/www-project-webgoat/)
   - [DVWA](http://www.dvwa.co.uk/)

## 💡 핵심 과제

### 과제 1: OWASP ZAP 스캔
```bash
# OWASP ZAP CLI로 취약점 스캔
docker run -t owasp/zap2docker-stable zap-baseline.py \
    -t https://example.com \
    -r zap_report.html
```

### 과제 2: 보안 헤더 검증
```bash
# curl로 보안 헤더 확인
curl -I https://example.com

# 필수 보안 헤더
# X-Frame-Options: SAMEORIGIN
# X-Content-Type-Options: nosniff
# Content-Security-Policy: default-src 'self'
# Strict-Transport-Security: max-age=31536000
```

### 과제 3: 접근 제어 테스트
```python
# 권한 검증 테스트
import requests

# 일반 사용자 토큰으로 관리자 페이지 접근 시도
headers = {'Authorization': 'Bearer user_token'}
response = requests.get('https://api.example.com/admin/users', headers=headers)

if response.status_code == 403:
    print("✓ Access Control Working")
else:
    print("✗ Broken Access Control!")
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: OWASP Top 10 2021에서 1위를 차지한 취약점은?

1. SQL Injection
2. Broken Access Control
3. XSS
4. CSRF

**정답**: 2번

**해설**: 2021년 OWASP Top 10에서 Broken Access Control(접근 제어 실패)이 1위를 차지했습니다. 이전 5위에서 상승했으며, 전체 애플리케이션의 94%에서 발견되었습니다.

---

### 문제 2 (2023년 기출)
**문제**: SSRF(Server-Side Request Forgery) 공격의 특징은?

1. 클라이언트 측 스크립트 실행
2. 서버가 공격자가 지정한 URL로 요청
3. 데이터베이스 직접 조작
4. 세션 탈취

**정답**: 2번

**해설**: SSRF는 서버가 공격자가 제어하는 URL로 요청을 보내도록 만들어 내부 네트워크 접근, 포트 스캔 등을 수행하는 공격입니다.

---

### 문제 3 (2022년 기출)
**문제**: 보안 설정 오류(Security Misconfiguration)의 예가 아닌 것은?

1. 기본 계정 사용
2. 불필요한 기능 활성화
3. Prepared Statement 미사용
4. 에러 메시지에 스택 트레이스 노출

**정답**: 3번

**해설**: Prepared Statement 미사용은 Injection 취약점과 관련이 있으며, Security Misconfiguration과는 직접적인 관련이 없습니다.

---

### 문제 4 (2024년 기출)
**문제**: 안전하지 않은 설계(Insecure Design)를 방지하기 위한 원칙이 아닌 것은?

1. 최소 권한 원칙
2. 심층 방어
3. 기본 허용 정책
4. 완전한 중재

**정답**: 3번

**해설**: 보안 설계는 "기본 거부(Deny by Default)" 정책을 따라야 하며, 기본 허용 정책은 보안에 취약합니다.

---

### 문제 5 (2023년 기출)
**문제**: 암호화 실패(Cryptographic Failures)를 방지하기 위한 방법으로 적절하지 않은 것은?

1. HTTPS 사용
2. 강력한 암호화 알고리즘 사용 (AES-256)
3. MD5 해시 함수 사용
4. 민감 데이터 암호화

**정답**: 3번

**해설**: MD5는 충돌 공격에 취약한 약한 해시 함수로, 비밀번호 저장에는 bcrypt, scrypt, Argon2 등을 사용해야 합니다.

---

## 🎯 학습 체크리스트

- [ ] OWASP Top 10 2021 전체 목록 암기
- [ ] 각 취약점별 공격 시나리오 이해
- [ ] Broken Access Control 방어 기법
- [ ] 안전한 암호화 방법
- [ ] SSRF 공격 원리 및 방어
- [ ] 보안 헤더 설정 방법
- [ ] OWASP ZAP 사용법
