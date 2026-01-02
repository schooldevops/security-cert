# 02. TCP 3-Way Handshaking 및 4-Way Termination

## 📋 개요

TCP(Transmission Control Protocol)는 신뢰성 있는 연결 지향 통신을 제공하기 위해 3-Way Handshaking으로 연결을 설정하고, 4-Way Termination으로 연결을 종료합니다. 이 과정을 이해하면 SYN Flooding 등의 공격을 파악하고 방어할 수 있습니다.

## 📚 상세 내용

### 1. TCP 3-Way Handshaking

**연결 설정 과정**:

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Server as 서버
    
    Note over Client,Server: CLOSED 상태
    
    Client->>Server: 1. SYN<br/>(SEQ=100, SYN=1)
    Note over Client: SYN_SENT
    Note over Server: SYN_RECEIVED
    
    Server->>Client: 2. SYN+ACK<br/>(SEQ=200, ACK=101, SYN=1, ACK=1)
    
    Client->>Server: 3. ACK<br/>(SEQ=101, ACK=201, ACK=1)
    Note over Client,Server: ESTABLISHED
    
    Note over Client,Server: 데이터 전송 가능
```

**단계별 상세 설명**:

| 단계 | 송신자 | 플래그 | 시퀀스 번호 | ACK 번호 | 설명 |
|------|--------|--------|------------|----------|------|
| 1 | Client | SYN | 100 (임의) | - | 연결 요청 |
| 2 | Server | SYN+ACK | 200 (임의) | 101 | 연결 수락 + 확인 |
| 3 | Client | ACK | 101 | 201 | 최종 확인 |

**TCP 헤더 플래그**:

```mermaid
graph LR
    subgraph "TCP Flags (6비트)"
        URG["URG<br/>(Urgent)"]
        ACK["ACK<br/>(Acknowledgment)"]
        PSH["PSH<br/>(Push)"]
        RST["RST<br/>(Reset)"]
        SYN["SYN<br/>(Synchronize)"]
        FIN["FIN<br/>(Finish)"]
    end
    
    style SYN fill:#c8e6c9
    style ACK fill:#fff9c4
    style FIN fill:#ffcdd2
    style RST fill:#ffcdd2
```

### 2. TCP 4-Way Termination

**연결 종료 과정**:

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Server as 서버
    
    Note over Client,Server: ESTABLISHED 상태
    
    Client->>Server: 1. FIN<br/>(SEQ=300, FIN=1)
    Note over Client: FIN_WAIT_1
    Note over Server: CLOSE_WAIT
    
    Server->>Client: 2. ACK<br/>(ACK=301)
    Note over Client: FIN_WAIT_2
    
    Note over Server: 남은 데이터 전송
    
    Server->>Client: 3. FIN<br/>(SEQ=400, FIN=1)
    Note over Server: LAST_ACK
    
    Client->>Server: 4. ACK<br/>(ACK=401)
    Note over Client: TIME_WAIT (2MSL)
    Note over Server: CLOSED
    
    Note over Client: CLOSED
```

**TIME_WAIT 상태**:
- **목적**: 지연된 패킷 처리, 마지막 ACK 재전송 대비
- **대기 시간**: 2MSL (Maximum Segment Lifetime)
- **일반적 값**: 30초 ~ 2분

### 3. TCP 상태 전이도

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: 서버 시작
    CLOSED --> SYN_SENT: 클라이언트 연결 시도
    
    LISTEN --> SYN_RECEIVED: SYN 수신
    SYN_SENT --> ESTABLISHED: SYN+ACK 수신
    SYN_RECEIVED --> ESTABLISHED: ACK 수신
    
    ESTABLISHED --> FIN_WAIT_1: 연결 종료 시작
    ESTABLISHED --> CLOSE_WAIT: FIN 수신
    
    FIN_WAIT_1 --> FIN_WAIT_2: ACK 수신
    FIN_WAIT_2 --> TIME_WAIT: FIN 수신
    
    CLOSE_WAIT --> LAST_ACK: FIN 전송
    LAST_ACK --> CLOSED: ACK 수신
    
    TIME_WAIT --> CLOSED: 2MSL 대기 후
    CLOSED --> [*]
```

### 4. SYN Flooding 공격

**공격 원리**:

```mermaid
flowchart LR
    Attacker[공격자] -->|1. SYN 대량 전송| Server[서버]
    Server -->|2. SYN+ACK 전송| Void[응답 없음]
    Server -->|3. 연결 대기| Queue[Half-Open<br/>Connection Queue<br/>가득 참]
    Queue -->|4. 정상 연결 거부| Legitimate[정상 사용자]
    
    style Attacker fill:#ffcdd2
    style Queue fill:#ffcdd2
    style Legitimate fill:#fff9c4
```

**공격 시나리오**:
```python
# SYN Flooding 공격 예시 (교육용)
from scapy.all import *

target_ip = "192.168.1.100"
target_port = 80

# 위조된 소스 IP로 SYN 패킷 대량 전송
for i in range(1000):
    src_ip = f"192.168.{random.randint(1,254)}.{random.randint(1,254)}"
    packet = IP(src=src_ip, dst=target_ip) / \
             TCP(sport=random.randint(1024,65535), 
                 dport=target_port, 
                 flags="S")
    send(packet, verbose=0)
```

**방어 기법**:

1. **SYN Cookies**:
```bash
# Linux에서 SYN Cookies 활성화
echo 1 > /proc/sys/net/ipv4/tcp_syncookies

# 영구 설정
echo "net.ipv4.tcp_syncookies = 1" >> /etc/sysctl.conf
```

2. **연결 대기 큐 크기 조정**:
```bash
# SYN backlog 크기 증가
sysctl -w net.ipv4.tcp_max_syn_backlog=4096
```

3. **타임아웃 감소**:
```bash
# SYN-RECEIVED 타임아웃 감소
sysctl -w net.ipv4.tcp_synack_retries=2
```

### 5. TCP 세션 하이재킹

**공격 과정**:

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Attacker as 공격자
    participant Server as 서버
    
    Client->>Server: 정상 통신 (SEQ=1000)
    Server->>Client: ACK (ACK=1001)
    
    Note over Attacker: 패킷 스니핑으로<br/>SEQ 번호 획득
    
    Attacker->>Server: 위조 패킷 (SEQ=1001)
    Note over Server: 공격자 패킷 수락
    
    Client->>Server: 정상 패킷 (SEQ=1001)
    Server->>Client: RST (잘못된 SEQ)
    
    Note over Client: 연결 종료
    Note over Attacker,Server: 공격자가 세션 장악
```

## 🔗 출처 및 참고자료

1. **표준 문서**:
   - RFC 793 (Transmission Control Protocol)
   - RFC 1323 (TCP Extensions)

2. **참고 도서**:
   - "TCP/IP Illustrated, Volume 1" - W. Richard Stevens

## 💡 핵심 과제

### 과제 1: TCP 연결 상태 모니터링
```bash
# 현재 TCP 연결 상태 확인
netstat -an | grep tcp

# 상태별 통계
netstat -an | grep tcp | awk '{print $6}' | sort | uniq -c

# TIME_WAIT 상태 개수 확인
netstat -an | grep TIME_WAIT | wc -l
```

### 과제 2: Wireshark로 Handshake 분석
```bash
# TCP Handshake 필터
tcp.flags.syn==1 and tcp.flags.ack==0  # SYN
tcp.flags.syn==1 and tcp.flags.ack==1  # SYN+ACK
tcp.flags.syn==0 and tcp.flags.ack==1  # ACK
```

### 과제 3: SYN Flooding 방어 설정
```bash
#!/bin/bash
# syn_flood_defense.sh

# SYN Cookies 활성화
sysctl -w net.ipv4.tcp_syncookies=1

# SYN backlog 증가
sysctl -w net.ipv4.tcp_max_syn_backlog=8192

# SYN-ACK 재전송 횟수 감소
sysctl -w net.ipv4.tcp_synack_retries=2

# 설정 확인
sysctl -a | grep syn
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: TCP 3-Way Handshaking의 올바른 순서는?

1. SYN → ACK → SYN+ACK
2. SYN → SYN+ACK → ACK
3. ACK → SYN → SYN+ACK
4. SYN+ACK → SYN → ACK

**정답**: 2번

**해설**: 클라이언트가 SYN을 보내고, 서버가 SYN+ACK로 응답하며, 클라이언트가 ACK로 확인하는 3단계 과정입니다.

---

### 문제 2 (2023년 기출)
**문제**: TCP 4-Way Termination에서 TIME_WAIT 상태의 목적은?

1. 서버의 부하 감소
2. 지연된 패킷 처리 및 마지막 ACK 재전송 대비
3. 클라이언트의 메모리 절약
4. 새로운 연결 빠른 수립

**정답**: 2번

**해설**: TIME_WAIT는 지연된 패킷이 도착할 수 있는 시간을 대기하고, 마지막 ACK가 손실된 경우 재전송할 수 있도록 합니다.

---

### 문제 3 (2022년 기출)
**문제**: SYN Flooding 공격의 방어 기법이 아닌 것은?

1. SYN Cookies 사용
2. SYN backlog 크기 증가
3. 방화벽에서 모든 SYN 패킷 차단
4. SYN-ACK 재전송 횟수 감소

**정답**: 3번

**해설**: 모든 SYN 패킷을 차단하면 정상적인 연결도 불가능합니다. SYN Cookies, backlog 조정, 타임아웃 감소가 적절한 방어 기법입니다.

---

### 문제 4 (2024년 기출)
**문제**: TCP 헤더에서 연결 종료를 나타내는 플래그는?

1. SYN
2. ACK
3. FIN
4. RST

**정답**: 3번

**해설**: FIN(Finish) 플래그는 정상적인 연결 종료를 나타냅니다. RST는 비정상 종료에 사용됩니다.

---

### 문제 5 (2023년 기출)
**문제**: TCP 세션 하이재킹 공격을 방어하는 방법으로 적절하지 않은 것은?

1. IPsec 사용
2. SSL/TLS 암호화
3. 시퀀스 번호 예측 어렵게 설정
4. UDP 프로토콜로 전환

**정답**: 4번

**해설**: UDP로 전환하는 것은 세션 하이재킹 방어와 무관하며 오히려 신뢰성이 떨어집니다. IPsec, SSL/TLS, 예측 불가능한 시퀀스 번호가 적절한 방어 방법입니다.

---

## 🎯 학습 체크리스트

- [ ] TCP 3-Way Handshaking 과정 이해
- [ ] TCP 4-Way Termination 과정 파악
- [ ] TCP 상태 전이도 숙지
- [ ] SYN Flooding 공격 원리 및 방어 기법
- [ ] TCP 세션 하이재킹 이해
- [ ] netstat 명령어로 연결 상태 확인
- [ ] Wireshark로 TCP 패킷 분석
