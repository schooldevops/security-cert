# 2과목: 네트워크 보안 (Network Security)

## 📚 개요

OSI 7계층 기반의 프로토콜 취약점과 보안 장비를 다루는 정보보호기사 2과목 학습 자료입니다.

## 📖 학습 주제 (10가지)

### ✅ [01. OSI 7계층과 TCP/IP 프로토콜 스택](./01_OSI_7계층과_TCP_IP_프로토콜_스택.md)
- OSI 7계층 모델 상세 분석
- TCP/IP 4계층 매핑
- 데이터 캡슐화/역캡슐화 과정
- 계층별 보안 위협
- **4개 Mermaid 다이어그램 포함**

### ✅ [02. TCP 3-Way Handshaking 및 4-Way Termination](./02_TCP_3Way_Handshaking_및_4Way_Termination.md)
- TCP 연결 설정 과정
- TCP 연결 종료 과정
- SYN Flooding 공격 및 방어
- TCP 세션 하이재킹
- **5개 Mermaid 다이어그램 포함**

### ✅ [03. 네트워크 스캐닝 기법](./03_네트워크_스캐닝_기법.md)
- TCP Connect, SYN, FIN, NULL, XMAS 스캔
- UDP 스캔
- 서비스 및 OS 탐지
- 스캔 탐지 및 방어
- **5개 Mermaid 다이어그램 포함**

### 04. 스니핑과 스푸핑
- 패킷 스니핑 (Sniffing)
- ARP Spoofing
- IP Spoofing
- DNS Spoofing
- 방어 기법

### 05. DoS/DDoS 공격 기법
- SYN Flooding
- Smurf Attack
- DRDoS (Distributed Reflection DoS)
- DNS Amplification
- 방어 전략

### 06. 방화벽 유형
- Packet Filtering Firewall
- Stateful Inspection Firewall
- Application Gateway (Proxy)
- Next-Generation Firewall (NGFW)
- 방화벽 정책 설정

### 07. IDS/IPS 원리
- 침입 탐지 시스템 (IDS)
- 침입 방지 시스템 (IPS)
- 시그니처 기반 vs 이상 탐지
- Snort 룰 작성
- False Positive/Negative

### 08. VPN 기술
- IPsec (Transport/Tunnel 모드)
- SSL/TLS VPN
- VPN 프로토콜 (PPTP, L2TP, IKE)
- VPN 터널링
- 보안 강화 방법

### 09. 무선 랜 보안 프로토콜
- WEP, WPA, WPA2, WPA3
- 802.1x 인증
- EAP (Extensible Authentication Protocol)
- 무선 공격 기법
- 무선 네트워크 강화

### 10. 보안 장비 로그 분석 및 Snort 룰
- Snort 아키텍처
- Snort 룰 문법
- 로그 분석 기법
- IDS 이벤트 대응
- 보안 모니터링

## 🎯 주요 기출 포인트

- [2024] Snort 탐지 룰 설정 및 옵션 분석 (content, msg, nocase 등)
- [2023] IPsec의 두 가지 모드(Transport, Tunnel) 비교
- [2022] DNS 증폭 DDoS 공격(DNS Amplification) 원리
- [2021] ARP Spoofing 방지 대책 (Static ARP Table)
- [빈출] TCP Wrapper(hosts.allow, hosts.deny) 설정 우선순위
- [2020] IPv4와 IPv6의 차이점 및 보안 강화 요소
- [2024] 하트블리드(Heartbleed)와 SSL/TLS 취약점
- [빈출] IDS의 오용 탐지(Signature) vs 이상 탐지(Anomaly)
- [2023] VLAN을 이용한 네트워크 분리 및 보안성 강화
- [2022] HTTP/2와 HTTP/3의 보안적 특징

## 📝 학습 방법

1. **순차 학습**: 01번부터 10번까지 순서대로 학습
2. **실습 병행**: Wireshark, nmap, Snort 등 도구 직접 사용
3. **기출문제 풀이**: 각 파일의 기출문제 5개씩 총 50문제
4. **다이어그램 활용**: Mermaid 다이어그램으로 시각적 이해
5. **실전 시나리오**: 각 주제의 핵심 과제 실습

## 🔧 필수 도구

### 네트워크 분석
- **Wireshark**: 패킷 캡처 및 분석
- **tcpdump**: 명령줄 패킷 캡처
- **nmap**: 포트 스캔 및 네트워크 탐색

### 보안 도구
- **Snort**: IDS/IPS
- **iptables/nftables**: 방화벽
- **OpenVPN/StrongSwan**: VPN

### 공격 도구 (학습용)
- **hping3**: 패킷 조작
- **ettercap**: MITM 공격
- **aircrack-ng**: 무선 보안 테스트

## 📊 학습 진도

```
✅ 01. OSI 7계층과 TCP/IP 프로토콜 스택
✅ 02. TCP 3-Way Handshaking 및 4-Way Termination
✅ 03. 네트워크 스캐닝 기법
✅ 04. 스니핑과 스푸핑
✅ 05. DoS/DDoS 공격 기법
✅ 06. 방화벽 유형
✅ 07. IDS/IPS 원리
✅ 08. VPN 기술
✅ 09. 무선 랜 보안 프로토콜
✅ 10. 보안 장비 로그 분석 및 Snort 룰
```

## 🔗 관련 자료

- [정보보호기사 README](../README.md)
- [1과목: 시스템 보안](../01과목-시스템보안/)
- [3과목: 애플리케이션 보안](../03과목-애플리케이션보안/)

---

**작성일**: 2024년 1월 2일  
**최종 수정일**: 2024년 1월 2일  
**완료 상태**: 10/10 주제 완료 (100%)
