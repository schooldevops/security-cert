# 1과목: 시스템 보안 (System Security)

## 📚 개요

운영체제(OS)의 구조와 권한 관리, 취약점 공격 기법을 다루는 정보보호기사 1과목 학습 자료입니다.

## 📖 학습 주제 (10가지)

### [01. 운영체제 핵심 구조](./01_운영체제_핵심_구조.md)
- Kernel, Shell, System Call의 동작 원리
- 커널 모드 vs 사용자 모드
- 시스템 콜 추적 및 분석
- 보안 관점에서의 OS 아키텍처

### [02. 리눅스/유닉스 파일 시스템 및 권한 관리](./02_리눅스_유닉스_파일시스템_및_권한관리.md)
- chmod, chown, umask 명령어
- 파일 권한 (rwx) 이해
- ACL (Access Control List)
- 권한 오설정 탐지 및 보안 강화

### [03. SetUID, SetGID, Sticky Bit](./03_SetUID_SetGID_StickyBit.md)
- 특수 권한의 개념과 동작 원리
- 보안상 위험성 및 공격 기법
- Race Condition 공격
- 안전한 프로그래밍 기법

### [04. 윈도우 보안 아키텍처](./04_윈도우_보안_아키텍처.md)
- SID (Security Identifier)
- ACL (Access Control List)
- SAM (Security Account Manager)
- 레지스트리 보안 및 가용성 보장

### [05. 사용자 인증 및 비밀번호 관리](./05_사용자_인증_및_비밀번호_관리.md)
- /etc/passwd, /etc/shadow 구조
- PAM (Pluggable Authentication Modules)
- 비밀번호 정책 설정
- 2단계 인증 (2FA)

### [06. 메모리 취약점 공격](./06_메모리_취약점_공격.md)
- Buffer Overflow 원리 및 공격 기법
- Race Condition (TOCTOU)
- ASLR, DEP, Stack Canary 방어 기법
- Format String 공격

### [07. 악성코드 유형](./07_악성코드_유형.md)
- Virus, Worm, Trojan, Ransomware
- 각 악성코드의 특징과 전파 방식
- 악성코드 분석 (정적/동적)
- 주요 사례 (WannaCry, Conficker 등)

### [08. 루트킷 탐지 및 대응](./08_루트킷_탐지_및_대응.md)
- 루트킷의 정의와 유형
- 시스템 콜 후킹 원리
- chkrootkit, rkhunter 사용법
- 무결성 검사 및 제거 방법

### [09. 시스템 로그 분석](./09_시스템_로그_분석.md)
- utmp, wtmp, btmp, lastlog
- syslog, auth.log 분석
- 로그 로테이션 및 중앙 집중화
- fail2ban, logwatch 활용

### [10. 클라우드 및 가상화 환경 보안](./10_클라우드_및_가상화_환경_보안.md)
- 하이퍼바이저 보안 (VM Escape)
- Docker/Kubernetes 보안
- 클라우드 서비스 모델 (IaaS, PaaS, SaaS)
- 제로 트러스트 아키텍처

## 🎯 주요 기출 포인트

- [2024] 리눅스 find 명령어를 이용한 권한 오설정 파일 탐지
- [2023] Buffer Overflow 대응책 (ASLR, DEP, Stack Guard)
- [2022] 윈도우 이벤트 로그 ID 및 이벤트 뷰어 분석
- [2021] Race Condition 공격의 원리와 symbolic link 활용법
- [빈출] 리눅스 부팅 로그 및 syslog 설정 파일 분석
- [2020] 파일 시스템 무결성 점검 도구 (Tripwire 등)
- [2023] 좀비 프로세스 발생 원인 및 해결 방법
- [2024] 윈도우 레지스트리 보안 및 주요 키 분석
- [빈출] PAM(Pluggable Authentication Modules) 설정 방식
- [2022] CPU 취약점 (Spectre, Meltdown)의 개념

## 📝 학습 방법

1. **순차 학습**: 01번부터 10번까지 순서대로 학습
2. **실습 병행**: 각 주제의 핵심 과제를 직접 실습
3. **기출문제 풀이**: 각 파일의 기출문제 5개씩 총 50문제 풀이
4. **체크리스트 활용**: 각 파일의 학습 체크리스트로 진도 확인
5. **참고자료 활용**: 출처 및 참고자료로 심화 학습

## 🔗 관련 자료

- [정보보호기사 README](../README.md)
- [2과목: 네트워크 보안](../02과목-네트워크보안/)
- [3과목: 애플리케이션 보안](../03과목-애플리케이션보안/)
- [4과목: 정보보안 일반](../04과목-정보보안일반/)
- [5과목: 정보보안 관리 및 법규](../05과목-정보보안관리및법규/)

## 📊 학습 진도

```
□ 01. 운영체제 핵심 구조
□ 02. 리눅스/유닉스 파일 시스템 및 권한 관리
□ 03. SetUID, SetGID, Sticky Bit
□ 04. 윈도우 보안 아키텍처
□ 05. 사용자 인증 및 비밀번호 관리
□ 06. 메모리 취약점 공격
□ 07. 악성코드 유형
□ 08. 루트킷 탐지 및 대응
□ 09. 시스템 로그 분석
□ 10. 클라우드 및 가상화 환경 보안
```

---

**작성일**: 2024년 1월 15일  
**최종 수정일**: 2024년 1월 15일
