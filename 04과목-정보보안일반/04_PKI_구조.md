# 04. PKI(공개키 기반 구조)

## 📋 개요

PKI(Public Key Infrastructure)는 공개키 암호화를 안전하게 사용하기 위한 인프라로, 인증서 발급, 관리, 폐기 등을 담당합니다.

## 📚 상세 내용

### 1. PKI 구성 요소

```mermaid
graph TB
    PKI[PKI 구성 요소]
    
    PKI --> CA[CA<br/>Certificate Authority<br/>인증 기관]
    PKI --> RA[RA<br/>Registration Authority<br/>등록 기관]
    PKI --> VA[VA<br/>Validation Authority<br/>검증 기관]
    PKI --> Repository[Repository<br/>저장소]
    PKI --> User[End Entity<br/>최종 사용자]
    
    CA --> Issue[인증서 발급]
    CA --> Revoke[인증서 폐기]
    CA --> Sign[인증서 서명]
    
    RA --> Verify[신원 확인]
    RA --> Register[등록 처리]
    
    VA --> CRL[CRL 관리]
    VA --> OCSP[OCSP 응답]
    
    Repository --> Store[인증서 저장]
    Repository --> Publish[CRL 게시]
    
    style CA fill:#c8e6c9
    style RA fill:#fff9c4
    style VA fill:#e1f5ff
```

### 2. CA (Certificate Authority)

**CA의 역할**:
- 인증서 발급 및 서명
- 인증서 폐기 (CRL 발행)
- 키 쌍 생성 (선택적)
- 인증서 갱신

**CA 계층 구조**:
```mermaid
graph TB
    Root[Root CA<br/>최상위 인증 기관<br/>오프라인 보관]
    
    Root --> Policy1[Policy CA 1<br/>정책 인증 기관]
    Root --> Policy2[Policy CA 2]
    
    Policy1 --> Issue1[Issuing CA 1<br/>발급 인증 기관]
    Policy1 --> Issue2[Issuing CA 2]
    Policy2 --> Issue3[Issuing CA 3]
    
    Issue1 --> End1[End Entity<br/>최종 사용자]
    Issue2 --> End2[Server<br/>서버]
    Issue3 --> End3[Device<br/>디바이스]
    
    style Root fill:#ffcdd2
    style Policy1 fill:#fff9c4
    style Issue1 fill:#c8e6c9
```

### 3. 인증서 생명주기

```mermaid
flowchart TD
    Start[인증서 요청] --> Generate[키 쌍 생성]
    Generate --> CSR[CSR 생성]
    CSR --> Submit[RA에 제출]
    
    Submit --> Verify[신원 확인]
    Verify --> Approve{승인?}
    
    Approve -->|Yes| Issue[CA가 인증서 발급]
    Approve -->|No| Reject[거부]
    
    Issue --> Active[활성 상태]
    Active --> Use[인증서 사용]
    
    Use --> Check{만료 또는 폐기?}
    Check -->|만료| Expire[만료]
    Check -->|폐기| Revoke[폐기<br/>CRL 등록]
    Check -->|계속 사용| Use
    
    Expire --> Renew{갱신?}
    Renew -->|Yes| CSR
    Renew -->|No| End[종료]
    
    Revoke --> End
    
    style Active fill:#c8e6c9
    style Revoke fill:#ffcdd2
    style Expire fill:#fff9c4
```

### 4. 신뢰 모델

**계층적 신뢰 모델**:
- 단일 루트 CA
- 트리 구조
- 명확한 신뢰 경로
- 예: 웹 브라우저 신뢰 저장소

**분산 신뢰 모델 (Web of Trust)**:
- 중앙 CA 없음
- P2P 신뢰 관계
- 사용자 간 상호 서명
- 예: PGP/GPG

**교차 인증 모델**:
- 여러 루트 CA
- CA 간 상호 인증
- 신뢰 브리지

### 5. 인증서 정책 (CP)과 인증 업무 준칙 (CPS)

**CP (Certificate Policy)**:
- 인증서 사용 목적 및 범위
- 인증서 유형별 정책
- 보안 요구사항

**CPS (Certification Practice Statement)**:
- CA의 운영 절차
- 인증서 발급 프로세스
- 보안 통제 방법

### 6. PKI 구현 예시

```python
from cryptography import x509
from cryptography.x509.oid import NameOID, ExtensionOID
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import rsa
import datetime

# CA 키 쌍 생성
ca_private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048
)
ca_public_key = ca_private_key.public_key()

# CA 인증서 생성 (자체 서명)
ca_subject = ca_issuer = x509.Name([
    x509.NameAttribute(NameOID.COUNTRY_NAME, "KR"),
    x509.NameAttribute(NameOID.STATE_OR_PROVINCE_NAME, "Seoul"),
    x509.NameAttribute(NameOID.ORGANIZATION_NAME, "My CA"),
    x509.NameAttribute(NameOID.COMMON_NAME, "My Root CA"),
])

ca_cert = x509.CertificateBuilder().subject_name(
    ca_subject
).issuer_name(
    ca_issuer
).public_key(
    ca_public_key
).serial_number(
    x509.random_serial_number()
).not_valid_before(
    datetime.datetime.utcnow()
).not_valid_after(
    datetime.datetime.utcnow() + datetime.timedelta(days=3650)
).add_extension(
    x509.BasicConstraints(ca=True, path_length=None),
    critical=True,
).sign(ca_private_key, hashes.SHA256())

print("CA Certificate created")

# 사용자 인증서 발급
user_private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048
)

user_subject = x509.Name([
    x509.NameAttribute(NameOID.COUNTRY_NAME, "KR"),
    x509.NameAttribute(NameOID.ORGANIZATION_NAME, "User Org"),
    x509.NameAttribute(NameOID.COMMON_NAME, "user@example.com"),
])

user_cert = x509.CertificateBuilder().subject_name(
    user_subject
).issuer_name(
    ca_subject
).public_key(
    user_private_key.public_key()
).serial_number(
    x509.random_serial_number()
).not_valid_before(
    datetime.datetime.utcnow()
).not_valid_after(
    datetime.datetime.utcnow() + datetime.timedelta(days=365)
).add_extension(
    x509.BasicConstraints(ca=False, path_length=None),
    critical=True,
).sign(ca_private_key, hashes.SHA256())

print("User Certificate issued")
```

### 7. PKI 보안 고려사항

**CA 보안**:
- 루트 CA 오프라인 보관
- HSM (Hardware Security Module) 사용
- 물리적 보안 강화
- 이중 통제 (Dual Control)

**키 관리**:
- 안전한 키 생성
- 키 백업 및 복구
- 키 폐기 절차
- 키 길이 정책

## 🔗 출처 및 참고자료

1. **표준 문서**:
   - [RFC 5280 - PKI Certificate](https://tools.ietf.org/html/rfc5280)
   - [RFC 3647 - PKI CP and CPS](https://tools.ietf.org/html/rfc3647)

## 💡 핵심 과제

### 과제 1: CA 인증서 생성
```bash
# OpenSSL로 CA 설정
mkdir -p ca/{certs,crl,newcerts,private}
touch ca/index.txt
echo 1000 > ca/serial

# CA 개인키 생성
openssl genrsa -aes256 -out ca/private/ca.key 4096

# CA 인증서 생성
openssl req -new -x509 -days 3650 -key ca/private/ca.key \
    -out ca/certs/ca.crt \
    -subj "/C=KR/ST=Seoul/O=My CA/CN=Root CA"
```

### 과제 2: 사용자 인증서 발급
```bash
# 사용자 키 생성
openssl genrsa -out user.key 2048

# CSR 생성
openssl req -new -key user.key -out user.csr \
    -subj "/C=KR/O=User/CN=user@example.com"

# CA로 인증서 발급
openssl ca -config openssl.cnf -in user.csr \
    -out user.crt -days 365
```

### 과제 3: 인증서 체인 검증
```python
def verify_certificate_chain(cert, intermediate_cert, root_cert):
    """인증서 체인 검증"""
    from cryptography import x509
    from cryptography.hazmat.backends import default_backend
    
    # 인증서 로드
    with open(cert, 'rb') as f:
        end_cert = x509.load_pem_x509_certificate(f.read(), default_backend())
    
    with open(intermediate_cert, 'rb') as f:
        inter_cert = x509.load_pem_x509_certificate(f.read(), default_backend())
    
    with open(root_cert, 'rb') as f:
        root = x509.load_pem_x509_certificate(f.read(), default_backend())
    
    # 검증 로직
    # 1. 최종 인증서가 중간 CA로 서명되었는지
    # 2. 중간 CA가 루트 CA로 서명되었는지
    # 3. 유효기간 확인
    
    print(f"End cert issuer: {end_cert.issuer}")
    print(f"Intermediate cert subject: {inter_cert.subject}")
    print(f"Intermediate cert issuer: {inter_cert.issuer}")
    print(f"Root cert subject: {root.subject}")
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: PKI에서 CA의 역할이 아닌 것은?

1. 인증서 발급
2. 인증서 폐기
3. 비밀번호 저장
4. 인증서 서명

**정답**: 3번

**해설**: CA는 인증서 발급, 폐기, 서명을 담당하지만 사용자 비밀번호 저장은 CA의 역할이 아닙니다.

---

### 문제 2 (2023년 기출)
**문제**: RA(Registration Authority)의 역할은?

1. 인증서 서명
2. 신원 확인 및 등록
3. CRL 발행
4. 키 생성

**정답**: 2번

**해설**: RA는 사용자의 신원을 확인하고 등록을 처리하는 역할을 담당합니다.

---

### 문제 3 (2024년 기출)
**문제**: 루트 CA의 특징은?

1. 중간 CA가 서명
2. 자체 서명(Self-signed)
3. 유효기간 짧음
4. 온라인 운영

**정답**: 2번

**해설**: 루트 CA는 자기 자신의 개인키로 서명한 자체 서명 인증서를 사용합니다.

---

### 문제 4 (2023년 기출)
**문제**: PKI에서 인증서 폐기 정보를 확인하는 방법이 아닌 것은?

1. CRL
2. OCSP
3. DNS
4. SCVP

**정답**: 3번

**해설**: CRL, OCSP, SCVP는 인증서 폐기 정보 확인 방법이지만, DNS는 관련이 없습니다.

---

### 문제 5 (2024년 기출)
**문제**: HSM(Hardware Security Module)의 용도는?

1. 네트워크 속도 향상
2. 암호화 키 안전 보관
3. 데이터 압축
4. 로그 저장

**정답**: 2번

**해설**: HSM은 암호화 키를 안전하게 생성, 저장, 관리하는 하드웨어 장치입니다.

---

## 🎯 학습 체크리스트

- [ ] PKI 구성 요소 이해
- [ ] CA, RA, VA 역할
- [ ] 인증서 생명주기
- [ ] 신뢰 모델 종류
- [ ] CP vs CPS
- [ ] CA 인증서 생성
- [ ] 인증서 체인 검증
