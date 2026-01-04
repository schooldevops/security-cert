# 3과목: 애플리케이션 보안 (Application Security)

## 📚 개요

웹, 이메일, 데이터베이스 등 소프트웨어 계층의 보안을 다루는 정보보호기사 3과목 학습 자료입니다.

## 📖 학습 주제 (10가지)

### 01. OWASP Top 10 웹 취약점
- OWASP Top 10 2021 상세 분석
- 각 취약점별 공격 시나리오
- 방어 전략 및 Best Practices
- 실전 예제 및 도구

### 02. SQL Injection 공격 및 방어
- Normal, Error-based, Blind, Time-based SQL Injection
- Prepared Statement 및 Parameterized Query
- ORM 사용 및 입력 검증
- WAF 및 탐지 기법

### 03. XSS(Cross-Site Scripting) 공격 유형
- Stored, Reflected, DOM-based XSS
- XSS 공격 시나리오
- Content Security Policy (CSP)
- 입력 검증 및 출력 인코딩

### 04. CSRF(Cross-Site Request Forgery) 공격
- CSRF 공격 원리
- CSRF 토큰 메커니즘
- SameSite 쿠키 속성
- Referer 검증

### 05. 파일 업로드 취약점
- 악성 파일 업로드 공격
- 파일 타입 검증
- 파일 저장 위치 분리
- 실행 권한 제어

### 06. 세션 관리 취약점
- 세션 하이재킹
- 세션 고정 공격
- 안전한 세션 ID 생성
- 쿠키 보안 속성 (HttpOnly, Secure, SameSite)

### 07. 인증 및 인가 메커니즘
- 비밀번호 기반 인증
- 다단계 인증 (MFA)
- OAuth 2.0 및 OpenID Connect
- JWT (JSON Web Token)

### 08. 암호화 및 해싱
- 대칭키 vs 비대칭키 암호화
- 해시 함수 (MD5, SHA, bcrypt)
- 솔트(Salt) 및 페퍼(Pepper)
- TLS/SSL 통신

### 09. 시큐어 코딩 원칙
- OWASP Secure Coding Practices
- 입력 검증 및 출력 인코딩
- 최소 권한 원칙
- 보안 코드 리뷰

### 10. API 보안
- REST API 보안
- API 인증 (API Key, OAuth, JWT)
- Rate Limiting
- API Gateway 보안

## 🎯 주요 기출 포인트

- [2024] SQL Injection 방지를 위한 Prepared Statement 원리
- [2023] Same Origin Policy(SOP)와 CORS 설정 보안
- [2022] 웹 셸(WebShell) 탐지 및 대응 시나리오
- [2021] SSL/TLS 핸드셰이크 단계별 상세 과정
- [빈출] 쿠키(Cookie) 보안 속성 (HttpOnly, Secure, SameSite)
- [2020] XML 외부 개체(XXE) 공격 기법과 방어
- [2024] API 보안 및 OAuth 2.0 인증 메커니즘
- [빈출] 데이터베이스 암호화 방식 비교
- [2023] 이메일 SPF 레코드 해석 및 설정 방법
- [2022] 서버 사이드 요청 위조(SSRF) 원리와 대응책

## 📝 학습 방법

1. **순차 학습**: 01번부터 10번까지 순서대로 학습
2. **실습 병행**: 취약한 웹 애플리케이션(DVWA, WebGoat)으로 실습
3. **기출문제 풀이**: 각 파일의 기출문제 5개씩 총 50문제
4. **도구 활용**: Burp Suite, OWASP ZAP 등
5. **코드 분석**: 취약한 코드와 안전한 코드 비교

## 🔧 필수 도구

### 취약점 스캐너
- **Burp Suite**: 웹 애플리케이션 보안 테스트
- **OWASP ZAP**: 오픈소스 웹 스캐너
- **Nikto**: 웹 서버 스캐너

### 실습 환경
- **DVWA**: Damn Vulnerable Web Application
- **WebGoat**: OWASP 학습 플랫폼
- **bWAPP**: 취약한 웹 앱

### 개발 도구
- **Postman**: API 테스트
- **SQLMap**: SQL Injection 자동화
- **XSStrike**: XSS 탐지 도구

## 📊 학습 진도

```
✅ 01. OWASP Top 10 웹 취약점
✅ 02. SQL Injection 공격 및 방어
✅ 03. XSS 공격 유형
✅ 04. CSRF 공격 원리
✅ 05. 파일 업로드 취약점
✅ 06. 세션 관리 취약점
✅ 07. 인증 및 인가 메커니즘
✅ 08. 암호화 및 해싱
✅ 09. 시큐어 코딩 원칙
✅ 10. API 보안
```

## 🔗 관련 자료

- [정보보호기사 README](../README.md)
- [1과목: 시스템 보안](../01과목-시스템보안/)
- [2과목: 네트워크 보안](../02과목-네트워크보안/)

---

**작성일**: 2024년 1월 2일  
**최종 수정일**: 2024년 1월 2일  
**완료 상태**: 10/10 주제 완료 (100%)
