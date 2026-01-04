# 04. CSRF(Cross-Site Request Forgery) 공격 원리

## 📋 개요

CSRF는 사용자가 의도하지 않은 요청을 공격자가 만든 웹 페이지를 통해 전송하게 만드는 공격입니다. CSRF 토큰, SameSite 쿠키, Referer 검증으로 방어할 수 있습니다.

## 📚 상세 내용

### 1. CSRF 공격 원리

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 은행 사이트
    participant A as 공격자 사이트
    
    U->>B: 로그인
    B->>U: 세션 쿠키 발급
    
    U->>A: 악성 사이트 방문
    A->>U: 악성 HTML 전송
    
    Note over U: 브라우저가 자동으로<br/>은행 사이트에 요청
    
    U->>B: POST /transfer<br/>to=attacker&amount=1000<br/>(세션 쿠키 자동 포함)
    B->>B: 세션 유효 → 송금 실행
    B->>U: 송금 완료
    
    Note over U,B: 사용자 의도와 무관하게<br/>송금 발생
```

### 2. CSRF 공격 시나리오

**취약한 은행 사이트**:
```php
<?php
// 취약한 송금 처리 (CSRF 방어 없음)
session_start();
if(isset($_SESSION['user'])) {
    $to = $_POST['to'];
    $amount = $_POST['amount'];
    
    // 송금 처리
    transfer($to, $amount);
    echo "송금 완료";
}
?>
```

**공격자의 악성 페이지**:
```html
<!-- 공격자 사이트: attacker.com/evil.html -->
<!DOCTYPE html>
<html>
<body>
    <h1>무료 경품 당첨!</h1>
    
    <!-- 자동 제출되는 숨겨진 폼 -->
    <form id="csrf" action="https://bank.com/transfer" method="POST">
        <input type="hidden" name="to" value="attacker">
        <input type="hidden" name="amount" value="1000000">
    </form>
    
    <script>
        document.getElementById('csrf').submit();
    </script>
    
    <!-- 또는 이미지 태그 이용 (GET 요청) -->
    <img src="https://bank.com/transfer?to=attacker&amount=1000000" style="display:none;">
</body>
</html>
```

### 3. CSRF vs XSS 비교

```mermaid
graph TB
    subgraph "CSRF"
        C1[공격자 사이트에서<br/>피해자 사이트로 요청]
        C2[세션 쿠키 자동 포함]
        C3[사용자 의도하지 않은<br/>행위 수행]
    end
    
    subgraph "XSS"
        X1[피해자 사이트에<br/>악성 스크립트 삽입]
        X2[피해자 브라우저에서<br/>스크립트 실행]
        X3[쿠키 탈취,<br/>세션 하이재킹]
    end
    
    style C1 fill:#ffcdd2
    style X1 fill:#f8bbd0
```

### 4. CSRF 토큰 방어

**토큰 생성 및 검증**:
```python
# Flask 예시
from flask import Flask, session, request, render_template
import secrets

app = Flask(__name__)
app.secret_key = 'your-secret-key'

@app.route('/transfer', methods=['GET'])
def transfer_form():
    # CSRF 토큰 생성
    csrf_token = secrets.token_hex(32)
    session['csrf_token'] = csrf_token
    
    return render_template('transfer.html', csrf_token=csrf_token)

@app.route('/transfer', methods=['POST'])
def transfer():
    # CSRF 토큰 검증
    token = request.form.get('csrf_token')
    if not token or token != session.get('csrf_token'):
        return "CSRF token validation failed", 403
    
    # 송금 처리
    to = request.form.get('to')
    amount = request.form.get('amount')
    # ... 송금 로직
    
    return "Transfer successful"
```

**HTML 폼에 토큰 포함**:
```html
<!-- transfer.html -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="{{ csrf_token }}">
    
    받는 사람: <input type="text" name="to"><br>
    금액: <input type="number" name="amount"><br>
    <button type="submit">송금</button>
</form>
```

### 5. SameSite 쿠키 속성

**SameSite 옵션**:
```python
# Flask에서 SameSite 쿠키 설정
from flask import Flask, make_response

app = Flask(__name__)

@app.route('/login', methods=['POST'])
def login():
    response = make_response("Login successful")
    
    # SameSite=Strict: 가장 강력한 보호
    response.set_cookie('session', 'value', 
                       samesite='Strict', 
                       secure=True,  # HTTPS만
                       httponly=True)  # JavaScript 접근 차단
    
    return response
```

**SameSite 옵션 비교**:

| 옵션 | 동작 | 보안 수준 | 사용 사례 |
|------|------|----------|----------|
| Strict | 다른 사이트에서 온 요청에 쿠키 전송 안 함 | 높음 | 은행, 금융 |
| Lax | GET 요청에만 쿠키 전송 (기본값) | 중간 | 일반 웹사이트 |
| None | 모든 요청에 쿠키 전송 (Secure 필수) | 낮음 | 임베디드 콘텐츠 |

### 6. Double Submit Cookie 패턴

```javascript
// 클라이언트 측
function getCookie(name) {
    const value = `; ${document.cookie}`;
    const parts = value.split(`; ${name}=`);
    if (parts.length === 2) return parts.pop().split(';').shift();
}

// AJAX 요청 시 CSRF 토큰 포함
fetch('/api/transfer', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-CSRF-Token': getCookie('csrf_token')  // 쿠키에서 토큰 읽기
    },
    body: JSON.stringify({
        to: 'recipient',
        amount: 1000,
        csrf_token: getCookie('csrf_token')  // 바디에도 포함
    })
});
```

```python
# 서버 측 검증
@app.route('/api/transfer', methods=['POST'])
def api_transfer():
    # 헤더와 쿠키의 토큰 비교
    header_token = request.headers.get('X-CSRF-Token')
    cookie_token = request.cookies.get('csrf_token')
    
    if not header_token or header_token != cookie_token:
        return jsonify({'error': 'CSRF validation failed'}), 403
    
    # 처리 로직
    data = request.json
    # ...
    return jsonify({'status': 'success'})
```

### 7. Referer 검증

```python
from urllib.parse import urlparse

@app.route('/transfer', methods=['POST'])
def transfer():
    referer = request.headers.get('Referer')
    
    if not referer:
        return "Missing Referer header", 403
    
    # Referer 도메인 검증
    referer_domain = urlparse(referer).netloc
    allowed_domains = ['bank.com', 'www.bank.com']
    
    if referer_domain not in allowed_domains:
        return "Invalid Referer", 403
    
    # 송금 처리
    # ...
    return "Transfer successful"
```

### 8. CSRF 방어 종합

```mermaid
flowchart TD
    Request[요청 수신] --> Check1{CSRF 토큰<br/>검증}
    Check1 -->|실패| Deny1[거부]
    Check1 -->|성공| Check2{SameSite<br/>쿠키 확인}
    
    Check2 -->|실패| Deny2[거부]
    Check2 -->|성공| Check3{Referer<br/>검증}
    
    Check3 -->|실패| Deny3[거부]
    Check3 -->|성공| Check4{중요 작업?}
    
    Check4 -->|Yes| MFA[2단계 인증<br/>요구]
    Check4 -->|No| Allow[허용]
    
    MFA -->|성공| Allow
    MFA -->|실패| Deny4[거부]
    
    style Deny1 fill:#ffcdd2
    style Deny2 fill:#ffcdd2
    style Deny3 fill:#ffcdd2
    style Deny4 fill:#ffcdd2
    style Allow fill:#c8e6c9
```

## 🔗 출처 및 참고자료

1. **OWASP**:
   - [CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

2. **표준 문서**:
   - [RFC 6265 - HTTP State Management (Cookies)](https://tools.ietf.org/html/rfc6265)

## 💡 핵심 과제

### 과제 1: CSRF 토큰 구현
```python
# Django에서 CSRF 보호
from django.views.decorators.csrf import csrf_protect
from django.middleware.csrf import get_token

@csrf_protect
def transfer_view(request):
    if request.method == 'POST':
        # Django가 자동으로 CSRF 검증
        to = request.POST.get('to')
        amount = request.POST.get('amount')
        # 처리 로직
        return HttpResponse("Success")
    else:
        # 템플릿에 {% csrf_token %} 포함
        return render(request, 'transfer.html')
```

### 과제 2: SameSite 쿠키 테스트
```bash
# 쿠키 확인
curl -I https://example.com/login

# Set-Cookie 헤더 확인
# Set-Cookie: session=abc123; SameSite=Strict; Secure; HttpOnly
```

### 과제 3: CSRF 공격 시뮬레이션
```html
<!-- 테스트용 CSRF 페이지 -->
<!DOCTYPE html>
<html>
<body>
    <h1>CSRF Test</h1>
    <form action="http://target.com/transfer" method="POST">
        <input type="hidden" name="to" value="test">
        <input type="hidden" name="amount" value="1">
        <button type="submit">Test CSRF</button>
    </form>
</body>
</html>
```

## 📝 주요 기출문제

### 문제 1 (2023년 기출)
**문제**: CSRF 공격의 특징은?

1. 악성 스크립트를 피해자 사이트에 삽입
2. 사용자가 의도하지 않은 요청을 전송
3. 데이터베이스 직접 조작
4. 네트워크 패킷 스니핑

**정답**: 2번

**해설**: CSRF는 사용자가 인증된 상태에서 공격자가 만든 페이지를 통해 의도하지 않은 요청을 전송하게 만드는 공격입니다.

---

### 문제 2 (2024년 기출)
**문제**: CSRF 방어 기법이 아닌 것은?

1. CSRF 토큰 사용
2. SameSite 쿠키 속성
3. Referer 검증
4. Prepared Statement

**정답**: 4번

**해설**: Prepared Statement는 SQL Injection 방어 기법이며, CSRF와는 관련이 없습니다.

---

### 문제 3 (2022년 기출)
**문제**: SameSite 쿠키 속성 중 가장 강력한 보호를 제공하는 것은?

1. None
2. Lax
3. Strict
4. Secure

**정답**: 3번

**해설**: SameSite=Strict는 다른 사이트에서 온 모든 요청에 쿠키를 전송하지 않아 가장 강력한 CSRF 보호를 제공합니다.

---

### 문제 4 (2024년 기출)
**문제**: CSRF와 XSS의 차이점은?

1. CSRF는 클라이언트 측, XSS는 서버 측 공격
2. CSRF는 요청 위조, XSS는 스크립트 삽입
3. CSRF는 GET만, XSS는 POST만 사용
4. 둘 다 동일한 공격

**정답**: 2번

**해설**: CSRF는 사용자의 요청을 위조하는 공격이고, XSS는 악성 스크립트를 삽입하여 실행시키는 공격입니다.

---

### 문제 5 (2023년 기출)
**문제**: Double Submit Cookie 패턴의 원리는?

1. 쿠키를 두 번 전송
2. 쿠키와 요청 파라미터의 토큰 비교
3. 두 개의 다른 쿠키 사용
4. 쿠키 암호화

**정답**: 2번

**해설**: Double Submit Cookie는 쿠키에 저장된 토큰과 요청 파라미터(또는 헤더)의 토큰을 비교하여 CSRF를 방어합니다.

---

## 🎯 학습 체크리스트

- [ ] CSRF 공격 원리 이해
- [ ] CSRF vs XSS 차이점
- [ ] CSRF 토큰 구현 방법
- [ ] SameSite 쿠키 속성
- [ ] Double Submit Cookie 패턴
- [ ] Referer 검증
- [ ] 다층 방어 전략
