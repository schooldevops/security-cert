# 정보보호기사 과정

## 1과목: 시스템 보안 (System Security)

운영체제(OS)의 구조와 권한 관리, 취약점 공격 기법을 다룹니다.

### 주요 교육 내용 (10가지)

- 운영체제 핵심 구조 (Kernel, Shell, System Call)
- 리눅스/유닉스 파일 시스템 및 권한 관리 (chmod, chown, umask)
- SetUID, SetGID, Sticky Bit의 개념과 보안상 위험성
- 윈도우 보안 아키텍처 (SID, ACL, 가용성 보장)
- 사용자 인증 및 비밀번호 관리 (/etc/passwd, /etc/shadow)
- 메모리 취약점 공격 (Buffer Overflow, Race Condition)
- 악성코드 유형 (Virus, Worm, Trojan, Ransomware)
- 루트킷(Rootkit) 탐지 및 대응 기법
- 시스템 로그 분석 (utmp, wtmp, btmp, lastlog)
- 클라우드 및 가상화 환경 보안 기초

### 주요 기출 포인트 (10가지)

[2024] 리눅스 find 명령어를 이용한 권한 오설정 파일 탐지
[2023] Buffer Overflow 대응책 (ASLR, DEP, Stack Guard)
[2022] 윈도우 이벤트 로그 ID 및 이벤트 뷰어 분석
[2021] Race Condition 공격의 원리와 symbolic link 활용법
[빈출] 리눅스 부팅 로그 및 syslog 설정 파일 분석
[2020] 파일 시스템 무결성 점검 도구 (Tripwire 등)
[2023] 좀비 프로세스 발생 원인 및 해결 방법
[2024] 윈도우 레지스트리 보안 및 주요 키 분석
[빈출] PAM(Pluggable Authentication Modules) 설정 방식
[2022] CPU 취약점 (Spectre, Meltdown)의 개념

## 2과목: 네트워크 보안 (Network Security)

OSI 7계층 기반의 프로토콜 취약점과 보안 장비를 다룹니다.

### 주요 교육 내용 (10가지)

- OSI 7계층과 TCP/IP 프로토콜 스택 상세 분석
- TCP 3-Way Handshaking 및 4-Way Termination 과정
- 네트워크 스캐닝 기법 (TCP Connect, Stealth, UDP Scan)
- 스티핑(Sniffing)과 스푸핑(Spoofing: ARP, IP, DNS)
- DoS/DDoS 공격 기법 (SYN Flooding, Smurf, DRDoS)
- 방화벽(Firewall)의 유형 (Packet Filtering, Application Gateway)
- IDS(침입탐지시스템) 및 IPS(침입방지시스템) 원리
- VPN(가상사설망) 기술 (IPsec, SSL VPN)
- 무선 랜 보안 프로토콜 (WPA2, WPA3, 802.1x)
- 보안 장비 로그 분석 및 Snort 룰(Rule) 작성

### 주요 기출 포인트 (10가지)

[2024] Snort 탐지 룰 설정 및 옵션 분석 (content, msg, nocase 등)
[2023] IPsec의 두 가지 모드(Transport, Tunnel) 비교
[2022] DNS 증폭 DDoS 공격(DNS Amplification) 원리
[2021] ARP Spoofing 방지 대책 (Static ARP Table)
[빈출] TCP Wrapper(hosts.allow, hosts.deny) 설정 우선순위
[2020] IPv4와 IPv6의 차이점 및 보안 강화 요소
[2024] 하트블리드(Heartbleed)와 SSL/TLS 취약점
[빈출] IDS의 오용 탐지(Signature) vs 이상 탐지(Anomaly)
[2023] VLAN을 이용한 네트워크 분리 및 보안성 강화
[2022] HTTP/2와 HTTP/3의 보안적 특징

## 3과목: 어플리케이션 보안 (Application Security)
웹, 이메일, DB 등 소프트웨어 계층의 보안을 다룹니다.

### 주요 교육 내용 (10가지)

- HTTP 프로토콜 구조와 메소드(GET, POST, OPTIONS) 보안
- 웹 서버 보안 설정 (Apache, Nginx, IIS)
- OWASP Top 10 웹 취약점 및 대응 전략
- SQL Injection (Normal, Error-based, Blind, Time-based)
- XSS(Stored, Reflected, DOM-based) 및 CSRF 차이점
- 이메일 보안 프로토콜 (PGP, S/MIME, PEM)
- 스팸 메일 차단 기술 (SPF, DKIM, DMARC)
- 데이터베이스 보안 (접근제어, 암호화, 오딧팅)
- DRM(디지털 저작권 관리) 및 워터마킹 기술
- 보안 소프트웨어 개발 생명주기 (Secure SDLC)

### 주요 기출 포인트 (10가지)

[2024] SQL Injection 방지를 위한 'Prepared Statement' 원리
[2023] Same Origin Policy(SOP)와 CORS 설정 보안
[2022] 웹 셸(WebShell) 탐지 및 대응 시나리오
[2021] SSL/TLS 핸드셰이크 단계별 상세 과정
[빈출] 쿠키(Cookie) 보안 속성 (HttpOnly, Secure, SameSite)
[2020] XML 외부 개체(XXE) 공격 기법과 방어
[2024] API 보안 및 OAuth 2.0 인증 메커니즘
[빈출] 데이터베이스 암호화 방식 (API, Filter, Plug-in) 비교
[2023] 이메일 SPF 레코드 해석 및 설정 방법
[2022] 서버 사이드 요청 위조(SSRF) 원리와 대응책

## 4과목: 정보보안 일반 (Cryptography)

암호학의 기초 원리와 인증 기술을 다룹니다.

### 주요 교육 내용 (10가지)

- 대칭키 암호화 알고리즘 (DES, AES, SEED, ARIA)
- 공개키 암호화 알고리즘 (RSA, Diffie-Hellman, ECC)
- 해시 함수 (MD5, SHA-256)와 솔팅(Salting)
- 디지털 서명 및 전자봉투 원리
- PKI(공개키 기반 구조)의 구성 요소와 인증서 규격 (X.509)
- 블록 암호 운용 모드 (ECB, CBC, CFB, OFB, CTR)
- 스테가노그래피(Steganography) 개념
- 사용자 인증 기술 (지식, 소유, 존재, 특징 기반)
- 접근제어 모델 (MAC, DAC, RBAC)
- 암호화 키 관리 및 키 복구 기술

### 주요 기출 포인트 (10가지)

[2024] 블록 암호의 CBC 모드 작동 방식과 초기화 벡터(IV)의 역할
[2023] 해시 함수의 충돌 저항성(Collision Resistance) 개념
[2022] Diffie-Hellman 키 교환 시 발생하는 Man-in-the-Middle 공격
[2021] 공개키 암호화 vs 공개키 디지털 서명의 목적 차이
[빈출] 벨-라파둘라(BLP) 모델과 비바(Biba) 모델의 규칙 비교
[2020] 제로 트러스트(Zero Trust) 보안 모델의 기본 원칙
[2024] 양자 내성 암호(PQC)의 필요성과 최근 동향
[빈출] 생체 인증의 오류율 (FAR vs FRR)과 CER 포인트
[2023] 전자서명법에 따른 인증서 효력 상실 조건
[2022] Kerberos 인증 프로토콜의 작동 단계

## 5과목: 정보보안 관리 및 법규 (Governance & Law)
관리적 보안 체계와 국내외 보안 관련 법률을 다룹니다.

### 주요 교육 내용 (10가지)

- 정보보호 관리체계(ISMS-P) 인증 제도 및 심사 항목
- 위험 관리 (Risk Assessment) 절차 및 위험 처리 전략
- 비즈니스 연속성 계획(BCP) 및 재해 복구 계획(DRP)
- 정보통신망법 주요 조항 및 준수 사항
- 개인정보보호법 (가명정보 처리, 개인정보 영향평가)
- 개인정보 안전성 확보조치 기준 (관리적, 기술적, 물리적)
- 정보보호 공시 제도 및 최고정보보호책임자(CISO) 지정
- 클라우드 보안인증(CSAP) 및 공공기관 보안 가이드라인
- 자산 식별 및 등급 부여 기준
- 정보보안 거버넌스 및 국제 표준 (ISO 27001)

### 주요 기출 포인트 (10가지)

[2024] 개인정보보호법상 '개인정보 전송요구권'의 정의와 범위
[2023] ISMS-P 인증 심사 시 결함 사례 및 조치 방안
[2022] 개인정보 침해 시 통지 및 신고 기한 (30억 원 이상 매출 기업 기준)
[2021] 위험 처리 전략 4가지 (회피, 전가, 완화, 수용) 예시
[빈출] 개인정보의 파기 절차 및 방법 (복구 불가능한 파기)
[2024] AI 기반 개인정보 처리 시 '설명요구권'에 대한 이해
[2020] 재해 복구 시스템의 유형 (Mirror, Hot, Warm, Cold Site)
[빈출] 개인정보 영향평가 대상 기관 및 평가 시기
[2023] 가명정보와 익명정보의 차이점 및 활용 범위
[2022] 정보보호 공시 의무 대상 기업 기준