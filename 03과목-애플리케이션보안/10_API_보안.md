# 10. API 보안

## 📋 개요

API(Application Programming Interface)는 현대 웹 애플리케이션의 핵심이며, 적절한 보안 조치가 필수입니다. API 인증, Rate Limiting, CORS, API Gateway 등을 학습합니다.

## 📚 상세 내용

### 1. API 보안 위협

```mermaid
graph TB
    API[API 보안 위협]
    
    API --> T1[인증 우회<br/>Broken Authentication]
    API --> T2[과도한 데이터 노출<br/>Excessive Data Exposure]
    API --> T3[Rate Limiting 부재<br/>DoS 공격]
    API --> T4[주입 공격<br/>Injection]
    API --> T5[권한 부여 실패<br/>Broken Authorization]
    
    style T1 fill:#ffcdd2
    style T2 fill:#f8bbd0
    style T3 fill:#e1bee7
```

### 2. API 인증 방식

**API Key 인증**:
```python
from flask import Flask, request, jsonify
from functools import wraps

app = Flask(__name__)

# API 키 저장소 (실제로는 DB 사용)
VALID_API_KEYS = {
    'key123': {'user': 'user1', 'tier': 'premium'},
    'key456': {'user': 'user2', 'tier': 'basic'}
}

def require_api_key(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        api_key = request.headers.get('X-API-Key')
        
        if not api_key:
            return jsonify({'error': 'API key required'}), 401
        
        if api_key not in VALID_API_KEYS:
            return jsonify({'error': 'Invalid API key'}), 401
        
        # API 키 정보를 request에 저장
        request.api_user = VALID_API_KEYS[api_key]
        
        return f(*args, **kwargs)
    return decorated

@app.route('/api/data')
@require_api_key
def get_data():
    return jsonify({
        'user': request.api_user['user'],
        'data': 'sensitive information'
    })
```

**Bearer Token (JWT) 인증**:
```python
import jwt
from datetime import datetime, timedelta

SECRET_KEY = 'your-secret-key'

def create_access_token(user_id):
    payload = {
        'user_id': user_id,
        'exp': datetime.utcnow() + timedelta(hours=1),
        'iat': datetime.utcnow()
    }
    return jwt.encode(payload, SECRET_KEY, algorithm='HS256')

def verify_token(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get('Authorization')
        
        if not token:
            return jsonify({'error': 'Token required'}), 401
        
        try:
            # Bearer <token> 형식
            token = token.split(' ')[1]
            payload = jwt.decode(token, SECRET_KEY, algorithms=['HS256'])
            request.user_id = payload['user_id']
            return f(*args, **kwargs)
        except jwt.ExpiredSignatureError:
            return jsonify({'error': 'Token expired'}), 401
        except jwt.InvalidTokenError:
            return jsonify({'error': 'Invalid token'}), 401
    
    return decorated

@app.route('/api/protected')
@verify_token
def protected_route():
    return jsonify({'user_id': request.user_id})
```

### 3. Rate Limiting

**Flask-Limiter 사용**:
```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)
limiter = Limiter(
    app,
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"]
)

@app.route('/api/search')
@limiter.limit("10 per minute")
def search():
    query = request.args.get('q')
    # 검색 로직
    return jsonify({'results': []})

@app.route('/api/upload')
@limiter.limit("5 per hour")
def upload():
    # 업로드 로직
    return jsonify({'status': 'success'})

# 사용자별 Rate Limiting
def get_user_id():
    return request.headers.get('X-API-Key', get_remote_address())

@app.route('/api/premium')
@limiter.limit("100 per minute", key_func=get_user_id)
def premium_api():
    return jsonify({'data': 'premium content'})
```

**Redis 기반 Rate Limiting**:
```python
import redis
from datetime import datetime

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def check_rate_limit(user_id, limit=10, window=60):
    """
    user_id: 사용자 ID
    limit: 허용 횟수
    window: 시간 윈도우 (초)
    """
    key = f"rate_limit:{user_id}"
    current_time = datetime.now().timestamp()
    
    # 오래된 요청 제거
    redis_client.zremrangebyscore(key, 0, current_time - window)
    
    # 현재 요청 수 확인
    request_count = redis_client.zcard(key)
    
    if request_count >= limit:
        return False, f"Rate limit exceeded. Try again in {window} seconds"
    
    # 현재 요청 기록
    redis_client.zadd(key, {current_time: current_time})
    redis_client.expire(key, window)
    
    return True, f"{limit - request_count - 1} requests remaining"

# 사용
@app.route('/api/data')
def api_data():
    user_id = request.headers.get('X-API-Key')
    
    allowed, message = check_rate_limit(user_id, limit=10, window=60)
    
    if not allowed:
        return jsonify({'error': message}), 429
    
    return jsonify({'data': 'content', 'message': message})
```

### 4. CORS (Cross-Origin Resource Sharing)

**CORS 설정**:
```python
from flask_cors import CORS

app = Flask(__name__)

# 모든 도메인 허용 (개발 환경)
# CORS(app)

# 특정 도메인만 허용 (프로덕션)
CORS(app, resources={
    r"/api/*": {
        "origins": ["https://example.com", "https://app.example.com"],
        "methods": ["GET", "POST", "PUT", "DELETE"],
        "allow_headers": ["Content-Type", "Authorization"],
        "expose_headers": ["X-Total-Count"],
        "supports_credentials": True,
        "max_age": 3600
    }
})

@app.route('/api/data')
def get_data():
    return jsonify({'data': 'content'})
```

**수동 CORS 헤더**:
```python
from flask import make_response

@app.route('/api/data')
def api_data():
    response = make_response(jsonify({'data': 'content'}))
    
    # CORS 헤더 설정
    response.headers['Access-Control-Allow-Origin'] = 'https://example.com'
    response.headers['Access-Control-Allow-Methods'] = 'GET, POST, OPTIONS'
    response.headers['Access-Control-Allow-Headers'] = 'Content-Type, Authorization'
    response.headers['Access-Control-Max-Age'] = '3600'
    
    return response

@app.route('/api/data', methods=['OPTIONS'])
def api_data_options():
    # Preflight 요청 처리
    response = make_response('')
    response.headers['Access-Control-Allow-Origin'] = 'https://example.com'
    response.headers['Access-Control-Allow-Methods'] = 'GET, POST, OPTIONS'
    response.headers['Access-Control-Allow-Headers'] = 'Content-Type, Authorization'
    return response
```

### 5. API Gateway

**API Gateway 아키텍처**:
```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant G as API Gateway
    participant A as 인증 서비스
    participant S1 as 서비스 1
    participant S2 as 서비스 2
    
    C->>G: API 요청
    G->>A: 토큰 검증
    A->>G: 검증 결과
    
    alt 인증 성공
        G->>G: Rate Limiting 확인
        G->>G: 요청 변환
        G->>S1: 내부 API 호출
        S1->>G: 응답
        G->>G: 응답 변환
        G->>C: 최종 응답
    else 인증 실패
        G->>C: 401 Unauthorized
    end
```

### 6. API 버전 관리

**URL 기반 버전 관리**:
```python
from flask import Blueprint

# v1 API
api_v1 = Blueprint('api_v1', __name__, url_prefix='/api/v1')

@api_v1.route('/users')
def get_users_v1():
    return jsonify({'version': 'v1', 'users': []})

# v2 API
api_v2 = Blueprint('api_v2', __name__, url_prefix='/api/v2')

@api_v2.route('/users')
def get_users_v2():
    # 새로운 필드 추가
    return jsonify({
        'version': 'v2',
        'users': [],
        'total_count': 0,
        'page': 1
    })

app.register_blueprint(api_v1)
app.register_blueprint(api_v2)
```

**헤더 기반 버전 관리**:
```python
@app.route('/api/users')
def get_users():
    version = request.headers.get('API-Version', 'v1')
    
    if version == 'v2':
        return jsonify({'version': 'v2', 'users': [], 'total_count': 0})
    else:
        return jsonify({'version': 'v1', 'users': []})
```

### 7. API 보안 Best Practices

**입력 검증**:
```python
from marshmallow import Schema, fields, validate, ValidationError

class UserSchema(Schema):
    username = fields.Str(required=True, validate=validate.Length(min=3, max=20))
    email = fields.Email(required=True)
    age = fields.Int(validate=validate.Range(min=0, max=150))

@app.route('/api/users', methods=['POST'])
def create_user():
    schema = UserSchema()
    
    try:
        # 입력 검증
        data = schema.load(request.json)
        
        # 사용자 생성 로직
        # ...
        
        return jsonify({'status': 'success', 'user': data}), 201
    except ValidationError as err:
        return jsonify({'errors': err.messages}), 400
```

**응답 필터링**:
```python
def filter_sensitive_data(user_data):
    # 민감한 정보 제거
    safe_data = {
        'id': user_data['id'],
        'username': user_data['username'],
        'email': user_data['email']
        # password_hash, ssn 등 제외
    }
    return safe_data

@app.route('/api/users/<int:user_id>')
def get_user(user_id):
    user = db.get_user(user_id)
    
    # 민감한 정보 필터링
    safe_user = filter_sensitive_data(user)
    
    return jsonify(safe_user)
```

## 🔗 출처 및 참고자료

1. **OWASP**:
   - [API Security Top 10](https://owasp.org/www-project-api-security/)
   - [REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

## 💡 핵심 과제

### 과제 1: API 모니터링
```python
import time
from functools import wraps

def monitor_api(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        start_time = time.time()
        
        try:
            result = f(*args, **kwargs)
            status = 'success'
            return result
        except Exception as e:
            status = 'error'
            raise
        finally:
            elapsed_time = time.time() - start_time
            
            # 로깅
            logging.info(f"API: {f.__name__}, Status: {status}, Time: {elapsed_time:.2f}s")
    
    return decorated

@app.route('/api/data')
@monitor_api
def get_data():
    return jsonify({'data': 'content'})
```

### 과제 2: API 문서화
```python
from flask_swagger_ui import get_swaggerui_blueprint

# Swagger UI 설정
SWAGGER_URL = '/api/docs'
API_URL = '/static/swagger.json'

swaggerui_blueprint = get_swaggerui_blueprint(
    SWAGGER_URL,
    API_URL,
    config={'app_name': "My API"}
)

app.register_blueprint(swaggerui_blueprint, url_prefix=SWAGGER_URL)
```

### 과제 3: API 테스트
```python
import requests

def test_api_authentication():
    # 인증 없이 요청
    response = requests.get('http://localhost:5000/api/data')
    assert response.status_code == 401
    
    # 유효한 API 키로 요청
    headers = {'X-API-Key': 'key123'}
    response = requests.get('http://localhost:5000/api/data', headers=headers)
    assert response.status_code == 200

def test_rate_limiting():
    headers = {'X-API-Key': 'key123'}
    
    # 10번 요청
    for i in range(10):
        response = requests.get('http://localhost:5000/api/search', headers=headers)
        assert response.status_code == 200
    
    # 11번째 요청 (제한 초과)
    response = requests.get('http://localhost:5000/api/search', headers=headers)
    assert response.status_code == 429
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: API 인증 방식이 아닌 것은?

1. API Key
2. OAuth 2.0
3. JWT
4. SQL Injection

**정답**: 4번

**해설**: SQL Injection은 공격 기법이며, API 인증 방식이 아닙니다.

---

### 문제 2 (2023년 기출)
**문제**: Rate Limiting의 목적은?

1. 성능 향상
2. DoS 공격 방어
3. 데이터 암호화
4. 사용자 인증

**정답**: 2번

**해설**: Rate Limiting은 과도한 요청을 제한하여 DoS 공격을 방어합니다.

---

### 문제 3 (2024년 기출)
**문제**: CORS의 의미는?

1. Cross-Origin Resource Sharing
2. Cross-Origin Request Security
3. Common Origin Resource Sharing
4. Central Origin Request System

**정답**: 1번

**해설**: CORS는 Cross-Origin Resource Sharing으로, 다른 도메인 간 리소스 공유를 제어합니다.

---

### 문제 4 (2023년 기출)
**문제**: API Gateway의 역할이 아닌 것은?

1. 인증/인가
2. Rate Limiting
3. 데이터베이스 저장
4. 요청 라우팅

**정답**: 3번

**해설**: API Gateway는 인증, Rate Limiting, 라우팅 등을 담당하지만, 데이터베이스 저장은 백엔드 서비스의 역할입니다.

---

### 문제 5 (2024년 기출)
**문제**: API 응답에서 제외해야 할 정보는?

1. 사용자 ID
2. 사용자 이름
3. 비밀번호 해시
4. 이메일

**정답**: 3번

**해설**: 비밀번호 해시는 민감한 정보로 API 응답에 포함하면 안 됩니다.

---

## 🎯 학습 체크리스트

- [ ] API 인증 방식 (API Key, JWT, OAuth)
- [ ] Rate Limiting 구현
- [ ] CORS 설정
- [ ] API Gateway 아키텍처
- [ ] API 버전 관리
- [ ] 입력 검증 및 응답 필터링
- [ ] API 모니터링 및 로깅
