# 01. OSI 7계층과 TCP/IP 프로토콜 스택

## 📋 개요

OSI 7계층 모델과 TCP/IP 프로토콜 스택은 네트워크 통신의 기본 구조를 이해하는 핵심 개념입니다. 각 계층의 역할과 프로토콜을 이해하면 네트워크 보안 취약점을 파악하고 적절한 방어 전략을 수립할 수 있습니다.

## 📚 상세 내용

### 1. OSI 7계층 모델

**OSI (Open Systems Interconnection) 참조 모델**:

```mermaid
graph TB
    subgraph "OSI 7계층"
        L7["7계층: 응용 계층<br/>(Application Layer)<br/>HTTP, FTP, SMTP, DNS"]
        L6["6계층: 표현 계층<br/>(Presentation Layer)<br/>암호화, 압축, 인코딩"]
        L5["5계층: 세션 계층<br/>(Session Layer)<br/>세션 관리, 동기화"]
        L4["4계층: 전송 계층<br/>(Transport Layer)<br/>TCP, UDP"]
        L3["3계층: 네트워크 계층<br/>(Network Layer)<br/>IP, ICMP, ARP"]
        L2["2계층: 데이터 링크 계층<br/>(Data Link Layer)<br/>Ethernet, PPP, MAC"]
        L1["1계층: 물리 계층<br/>(Physical Layer)<br/>케이블, 허브, 리피터"]
    end
    
    L7 --> L6
    L6 --> L5
    L5 --> L4
    L4 --> L3
    L3 --> L2
    L2 --> L1
    
    style L7 fill:#e3f2fd
    style L6 fill:#f3e5f5
    style L5 fill:#fff3e0
    style L4 fill:#e8f5e9
    style L3 fill:#fff9c4
    style L2 fill:#ffebee
    style L1 fill:#f1f8e9
```

**각 계층별 상세 설명**:

| 계층 | 이름 | 주요 기능 | 프로토콜/장비 | PDU |
|------|------|----------|--------------|-----|
| 7 | Application | 사용자 인터페이스 제공 | HTTP, FTP, SMTP, DNS | Data |
| 6 | Presentation | 데이터 형식 변환, 암호화 | SSL/TLS, JPEG, MPEG | Data |
| 5 | Session | 세션 설정/유지/종료 | NetBIOS, RPC | Data |
| 4 | Transport | 종단 간 신뢰성 보장 | TCP, UDP | Segment |
| 3 | Network | 경로 설정, 논리 주소 | IP, ICMP, ARP, Router | Packet |
| 2 | Data Link | 물리 주소, 오류 검출 | Ethernet, Switch, MAC | Frame |
| 1 | Physical | 비트 전송 | Cable, Hub, Repeater | Bit |

### 2. TCP/IP 프로토콜 스택

**TCP/IP 4계층 모델**:

```mermaid
graph LR
    subgraph "OSI 7계층"
        O7[Application]
        O6[Presentation]
        O5[Session]
        O4[Transport]
        O3[Network]
        O2[Data Link]
        O1[Physical]
    end
    
    subgraph "TCP/IP 4계층"
        T4["Application<br/>(응용 계층)<br/>HTTP, FTP, DNS"]
        T3["Transport<br/>(전송 계층)<br/>TCP, UDP"]
        T2["Internet<br/>(인터넷 계층)<br/>IP, ICMP, ARP"]
        T1["Network Access<br/>(네트워크 접근)<br/>Ethernet, WiFi"]
    end
    
    O7 -.-> T4
    O6 -.-> T4
    O5 -.-> T4
    O4 -.-> T3
    O3 -.-> T2
    O2 -.-> T1
    O1 -.-> T1
    
    style T4 fill:#e1f5ff
    style T3 fill:#c8e6c9
    style T2 fill:#fff9c4
    style T1 fill:#ffcdd2
```

### 3. 데이터 캡슐화 과정

**송신 과정 (Encapsulation)**:

```mermaid
flowchart TD
    Start([사용자 데이터]) --> App[Application Layer<br/>데이터 생성]
    App --> Trans[Transport Layer<br/>+ TCP/UDP 헤더<br/>= Segment]
    Trans --> Net[Network Layer<br/>+ IP 헤더<br/>= Packet]
    Net --> Link[Data Link Layer<br/>+ Ethernet 헤더/트레일러<br/>= Frame]
    Link --> Phy[Physical Layer<br/>비트 스트림 변환]
    Phy --> Send([물리적 전송])
    
    style Start fill:#e1f5ff
    style Send fill:#c8e6c9
```

**수신 과정 (Decapsulation)**:

```mermaid
flowchart TD
    Recv([비트 수신]) --> Phy[Physical Layer<br/>프레임 재구성]
    Phy --> Link[Data Link Layer<br/>헤더/트레일러 제거<br/>→ Packet]
    Link --> Net[Network Layer<br/>IP 헤더 제거<br/>→ Segment]
    Net --> Trans[Transport Layer<br/>TCP/UDP 헤더 제거<br/>→ Data]
    Trans --> App[Application Layer<br/>데이터 전달]
    App --> End([사용자에게 전달])
    
    style Recv fill:#ffcdd2
    style End fill:#c8e6c9
```

### 4. 주요 프로토콜 분석

**응용 계층 프로토콜**:

| 프로토콜 | 포트 | 용도 | 보안 이슈 |
|---------|------|------|----------|
| HTTP | 80 | 웹 서비스 | 평문 전송 |
| HTTPS | 443 | 암호화 웹 | SSL/TLS 취약점 |
| FTP | 20, 21 | 파일 전송 | 평문 인증 |
| SFTP | 22 | 암호화 파일 전송 | SSH 기반 |
| SMTP | 25 | 메일 전송 | 스팸, 스푸핑 |
| POP3 | 110 | 메일 수신 | 평문 인증 |
| DNS | 53 | 도메인 해석 | DNS 스푸핑, 증폭 공격 |
| DHCP | 67, 68 | IP 자동 할당 | DHCP 스푸핑 |

**전송 계층 프로토콜 비교**:

```mermaid
graph TB
    subgraph TCP["TCP (Transmission Control Protocol)"]
        TCP1["연결 지향<br/>(Connection-Oriented)"]
        TCP2["신뢰성 보장<br/>(Reliable)"]
        TCP3["흐름 제어<br/>(Flow Control)"]
        TCP4["혼잡 제어<br/>(Congestion Control)"]
        TCP5["순서 보장<br/>(Ordered)"]
    end
    
    subgraph UDP["UDP (User Datagram Protocol)"]
        UDP1["비연결형<br/>(Connectionless)"]
        UDP2["신뢰성 미보장<br/>(Unreliable)"]
        UDP3["빠른 전송<br/>(Fast)"]
        UDP4["오버헤드 적음<br/>(Low Overhead)"]
        UDP5["실시간 전송<br/>(Real-time)"]
    end
    
    style TCP fill:#e8f5e9
    style UDP fill:#fff3e0
```

### 5. 계층별 보안 위협

**계층별 주요 공격**:

```mermaid
graph LR
    L7[7계층] --> A7["SQL Injection<br/>XSS<br/>CSRF"]
    L6[6계층] --> A6["SSL Stripping<br/>암호화 우회"]
    L5[5계층] --> A5["세션 하이재킹<br/>세션 고정"]
    L4[4계층] --> A4["SYN Flooding<br/>포트 스캔"]
    L3[3계층] --> A3["IP Spoofing<br/>Smurf Attack"]
    L2[2계층] --> A2["ARP Spoofing<br/>MAC Flooding"]
    L1[1계층] --> A1["도청<br/>케이블 절단"]
    
    style A7 fill:#ffcdd2
    style A4 fill:#ffcdd2
    style A3 fill:#ffcdd2
    style A2 fill:#ffcdd2
```

## 🔗 출처 및 참고자료

1. **표준 문서**:
   - ISO/IEC 7498-1 (OSI 참조 모델)
   - RFC 1122 (Internet Protocol Suite)
   - RFC 791 (Internet Protocol)

2. **참고 도서**:
   - "Computer Networking: A Top-Down Approach" - Kurose & Ross
   - "TCP/IP Illustrated" - W. Richard Stevens

3. **온라인 자료**:
   - [IETF RFC Database](https://www.ietf.org/rfc/)
   - [Cisco Networking Academy](https://www.netacad.com/)

## 💡 핵심 과제

### 과제 1: 패킷 캡처 및 분석
```bash
# Wireshark 또는 tcpdump 사용
sudo tcpdump -i eth0 -w capture.pcap

# HTTP 트래픽 필터링
tcpdump -i eth0 port 80 -A

# 특정 호스트 패킷 캡처
tcpdump -i eth0 host 192.168.1.100
```

### 과제 2: 프로토콜 계층 분석
```bash
# netstat으로 연결 상태 확인
netstat -an | grep ESTABLISHED

# 라우팅 테이블 확인
route -n
ip route show

# ARP 테이블 확인
arp -a
```

### 과제 3: 포트 스캔 실습
```bash
# nmap으로 포트 스캔
nmap -sT 192.168.1.1  # TCP Connect 스캔
nmap -sS 192.168.1.1  # SYN 스캔
nmap -sU 192.168.1.1  # UDP 스캔
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: OSI 7계층 모델에서 IP 프로토콜이 동작하는 계층은?

1. 2계층 (Data Link)
2. 3계층 (Network)
3. 4계층 (Transport)
4. 5계층 (Session)

**정답**: 2번

**해설**: IP(Internet Protocol)는 3계층인 네트워크 계층에서 동작하며, 논리적 주소 지정과 경로 설정을 담당합니다.

---

### 문제 2 (2023년 기출)
**문제**: TCP와 UDP의 차이점으로 옳지 않은 것은?

1. TCP는 연결 지향, UDP는 비연결형이다
2. TCP는 신뢰성을 보장하지만, UDP는 보장하지 않는다
3. TCP는 UDP보다 빠른 전송 속도를 가진다
4. TCP는 흐름 제어와 혼잡 제어를 수행한다

**정답**: 3번

**해설**: UDP가 TCP보다 빠릅니다. TCP는 연결 설정, 흐름 제어, 오류 검출 등의 오버헤드가 있어 UDP보다 느립니다.

---

### 문제 3 (2022년 기출)
**문제**: 데이터 링크 계층(2계층)에서 사용하는 주소는?

1. IP 주소
2. MAC 주소
3. 포트 번호
4. 도메인 이름

**정답**: 2번

**해설**: 데이터 링크 계층은 MAC(Media Access Control) 주소를 사용하여 물리적 주소 지정을 수행합니다. IP 주소는 3계층, 포트 번호는 4계층에서 사용됩니다.

---

### 문제 4 (2024년 기출)
**문제**: OSI 7계층에서 데이터 암호화를 주로 담당하는 계층은?

1. 응용 계층 (Application)
2. 표현 계층 (Presentation)
3. 세션 계층 (Session)
4. 전송 계층 (Transport)

**정답**: 2번

**해설**: 표현 계층(6계층)은 데이터의 형식 변환, 암호화/복호화, 압축/해제를 담당합니다. SSL/TLS는 표현 계층에서 동작합니다.

---

### 문제 5 (2023년 기출)
**문제**: TCP/IP 모델의 인터넷 계층에 해당하는 프로토콜이 아닌 것은?

1. IP
2. ICMP
3. ARP
4. TCP

**정답**: 4번

**해설**: TCP는 전송 계층 프로토콜입니다. IP, ICMP, ARP는 모두 인터넷 계층(OSI 3계층)에서 동작합니다.

---

## 🎯 학습 체크리스트

- [ ] OSI 7계층 각 계층의 역할 이해
- [ ] TCP/IP 4계층 모델과 OSI 모델 매핑
- [ ] 데이터 캡슐화/역캡슐화 과정 파악
- [ ] TCP와 UDP의 차이점 숙지
- [ ] 주요 응용 계층 프로토콜과 포트 번호 암기
- [ ] 계층별 보안 위협 이해
- [ ] Wireshark/tcpdump 사용법 습득
