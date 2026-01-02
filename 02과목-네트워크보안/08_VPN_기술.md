# 08. VPN(가상사설망) 기술

## 📋 개요

VPN(Virtual Private Network)은 공중 네트워크를 통해 안전한 통신 터널을 구성하는 기술입니다. IPsec, SSL/TLS VPN 등 다양한 프로토콜이 있으며, 원격 접속과 사이트 간 연결에 사용됩니다.

## 📚 상세 내용

### 1. VPN 개념 및 유형

**VPN 터널링**:

```mermaid
graph LR
    C[클라이언트<br/>192.168.1.10] -->|암호화된 터널| I[인터넷<br/>공중 네트워크]
    I -->|복호화| S[VPN 서버<br/>10.0.0.1]
    S --> LAN[내부 네트워크<br/>10.0.0.0/24]
    
    Note1[평문 데이터] --> Enc[암호화]
    Enc --> Tunnel[VPN 터널]
    Tunnel --> Dec[복호화]
    Dec --> Note2[평문 데이터]
    
    style Tunnel fill:#c8e6c9
```

**VPN 유형**:

```mermaid
graph TB
    VPN[VPN 유형]
    
    VPN --> RA[Remote Access VPN<br/>원격 접속]
    VPN --> SS[Site-to-Site VPN<br/>사이트 간 연결]
    
    RA --> RA1[개인 사용자 → 기업 네트워크]
    SS --> SS1[본사 ↔ 지사]
    
    VPN --> Tech[기술별 분류]
    Tech --> IPsec[IPsec VPN]
    Tech --> SSL[SSL/TLS VPN]
    Tech --> PPTP[PPTP]
    Tech --> L2TP[L2TP/IPsec]
    
    style IPsec fill:#c8e6c9
    style SSL fill:#c8e6c9
```

### 2. IPsec

**IPsec 프로토콜 스택**:

```mermaid
graph TB
    subgraph "IPsec 구성 요소"
        AH[AH<br/>Authentication Header<br/>무결성 + 인증]
        ESP[ESP<br/>Encapsulating Security Payload<br/>암호화 + 무결성 + 인증]
        IKE[IKE<br/>Internet Key Exchange<br/>키 교환 및 SA 협상]
    end
    
    subgraph "동작 모드"
        Transport[Transport Mode<br/>페이로드만 보호]
        Tunnel[Tunnel Mode<br/>전체 IP 패킷 보호]
    end
    
    AH --> Transport
    AH --> Tunnel
    ESP --> Transport
    ESP --> Tunnel
    
    style ESP fill:#c8e6c9
    style Tunnel fill:#c8e6c9
```

**Transport vs Tunnel 모드**:

```mermaid
sequenceDiagram
    participant O as 원본 IP 패킷
    participant T as Transport Mode
    participant Tu as Tunnel Mode
    
    Note over O: [IP Header][TCP][Data]
    
    O->>T: Transport Mode 적용
    Note over T: [IP Header][ESP Header][TCP][Data][ESP Trailer]<br/>IP 헤더는 그대로, 페이로드만 암호화
    
    O->>Tu: Tunnel Mode 적용
    Note over Tu: [New IP][ESP][Original IP][TCP][Data][ESP Trailer]<br/>전체 IP 패킷 암호화 + 새 IP 헤더 추가
```

**IPsec 설정 예시** (StrongSwan):
```bash
# /etc/ipsec.conf
config setup
    charondebug="ike 2, knl 2, cfg 2"

conn site-to-site
    left=203.0.113.1
    leftsubnet=192.168.1.0/24
    right=203.0.113.2
    rightsubnet=10.0.0.0/24
    ike=aes256-sha256-modp2048!
    esp=aes256-sha256!
    keyexchange=ikev2
    auto=start

# /etc/ipsec.secrets
203.0.113.1 203.0.113.2 : PSK "강력한비밀키"
```

### 3. SSL/TLS VPN

**SSL VPN 동작**:

```mermaid
sequenceDiagram
    participant C as 클라이언트<br/>(웹 브라우저)
    participant S as SSL VPN<br/>게이트웨이
    participant R as 내부 리소스
    
    C->>S: HTTPS 연결 (443)
    S->>C: 서버 인증서
    C->>S: 인증 (ID/PW, 인증서)
    S->>C: SSL 터널 수립
    
    Note over C,S: 암호화된 터널
    
    C->>S: 내부 리소스 요청
    S->>R: 프록시 역할
    R->>S: 응답
    S->>C: 암호화된 응답
```

**OpenVPN 설정**:
```bash
# /etc/openvpn/server.conf
port 1194
proto udp
dev tun

ca ca.crt
cert server.crt
key server.key
dh dh2048.pem

server 10.8.0.0 255.255.255.0
push "route 192.168.1.0 255.255.255.0"
push "dhcp-option DNS 8.8.8.8"

cipher AES-256-CBC
auth SHA256
tls-auth ta.key 0

user nobody
group nogroup
persist-key
persist-tun

status /var/log/openvpn-status.log
log-append /var/log/openvpn.log
verb 3
```

### 4. VPN 프로토콜 비교

**주요 VPN 프로토콜**:

| 프로토콜 | 계층 | 암호화 | 포트 | 장점 | 단점 |
|---------|------|--------|------|------|------|
| PPTP | L2 | MPPE | 1723/TCP | 빠름, 간단 | 취약한 보안 |
| L2TP/IPsec | L2 | IPsec | 1701/UDP, 500/UDP | 강력한 보안 | 느림, NAT 문제 |
| IPsec | L3 | AES, 3DES | 500/UDP, 4500/UDP | 강력한 보안 | 복잡한 설정 |
| SSL/TLS | L4-L7 | TLS | 443/TCP | 방화벽 통과 용이 | 오버헤드 |
| WireGuard | L3 | ChaCha20 | 51820/UDP | 빠름, 간단 | 비교적 신기술 |

### 5. VPN 보안 강화

**인증 강화**:
```bash
# 2단계 인증 (Google Authenticator)
# /etc/pam.d/sshd
auth required pam_google_authenticator.so

# 인증서 기반 인증
# OpenVPN 클라이언트 인증서 생성
./easyrsa build-client-full client1 nopass
```

**암호화 강화**:
```bash
# 강력한 암호화 알고리즘 사용
# IPsec
ike=aes256gcm16-prfsha384-ecp384!
esp=aes256gcm16-ecp384!

# OpenVPN
cipher AES-256-GCM
auth SHA512
tls-cipher TLS-ECDHE-RSA-WITH-AES-256-GCM-SHA384
```

**Split Tunneling vs Full Tunneling**:

```mermaid
graph TB
    subgraph "Full Tunneling"
        C1[클라이언트] -->|모든 트래픽| V1[VPN]
        V1 --> I1[인터넷]
        V1 --> L1[내부 네트워크]
    end
    
    subgraph "Split Tunneling"
        C2[클라이언트] -->|내부 트래픽만| V2[VPN]
        C2 -->|인터넷 트래픽| I2[인터넷<br/>직접 연결]
        V2 --> L2[내부 네트워크]
    end
    
    style V1 fill:#c8e6c9
    style V2 fill:#fff9c4
```

## 🔗 출처 및 참고자료

1. **표준 문서**:
   - RFC 4301 (IPsec Architecture)
   - RFC 5246 (TLS 1.2)
   - RFC 8446 (TLS 1.3)

2. **도구 문서**:
   - [OpenVPN Documentation](https://openvpn.net/community-resources/)
   - [StrongSwan Wiki](https://wiki.strongswan.org/)

## 💡 핵심 과제

### 과제 1: OpenVPN 서버 구축
```bash
#!/bin/bash
# openvpn_setup.sh

# OpenVPN 설치
apt-get install openvpn easy-rsa

# PKI 초기화
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa gen-dh
./easyrsa build-server-full server nopass

# 서버 설정
cp pki/ca.crt pki/issued/server.crt pki/private/server.key \
   pki/dh.pem /etc/openvpn/

# 서버 시작
systemctl start openvpn@server
systemctl enable openvpn@server
```

### 과제 2: IPsec VPN 연결 확인
```bash
# StrongSwan 상태 확인
ipsec status
ipsec statusall

# SA (Security Association) 확인
ip xfrm state
ip xfrm policy

# 연결 테스트
ping -c 4 10.0.0.1
```

### 과제 3: VPN 트래픽 분석
```bash
# VPN 인터페이스 트래픽 모니터링
tcpdump -i tun0 -n

# 암호화 전 패킷 확인
tcpdump -i eth0 port 1194 -X
```

## 📝 주요 기출문제

### 문제 1 (2023년 기출)
**문제**: IPsec의 두 가지 모드(Transport, Tunnel) 비교로 옳은 것은?

1. Transport는 전체 IP 패킷 암호화, Tunnel은 페이로드만 암호화
2. Transport는 페이로드만 암호화, Tunnel은 전체 IP 패킷 암호화
3. 둘 다 동일한 방식
4. Transport는 암호화 없음

**정답**: 2번

**해설**: Transport 모드는 페이로드만 보호하고 IP 헤더는 그대로 유지하며, Tunnel 모드는 전체 IP 패킷을 암호화하고 새로운 IP 헤더를 추가합니다.

---

### 문제 2 (2024년 기출)
**문제**: SSL VPN의 장점은?

1. 방화벽 통과가 용이 (443 포트 사용)
2. IPsec보다 빠른 속도
3. 클라이언트 소프트웨어 불필요
4. 모든 프로토콜 지원

**정답**: 1번

**해설**: SSL VPN은 HTTPS(443 포트)를 사용하므로 대부분의 방화벽을 통과할 수 있으며, 웹 브라우저만으로도 접속 가능합니다.

---

### 문제 3 (2022년 기출)
**문제**: VPN에서 사용하는 터널링 프로토콜이 아닌 것은?

1. PPTP
2. L2TP
3. IPsec
4. HTTP

**정답**: 4번

**해설**: HTTP는 웹 프로토콜이며 VPN 터널링 프로토콜이 아닙니다.

---

### 문제 4 (2024년 기출)
**문제**: IPsec에서 키 교환 및 SA 협상을 담당하는 프로토콜은?

1. AH
2. ESP
3. IKE
4. SSL

**정답**: 3번

**해설**: IKE(Internet Key Exchange)는 IPsec에서 암호화 키 교환과 Security Association 협상을 담당합니다.

---

### 문제 5 (2023년 기출)
**문제**: Split Tunneling의 특징은?

1. 모든 트래픽이 VPN을 통과
2. 내부 트래픽만 VPN을 통과, 인터넷은 직접 연결
3. VPN 사용 불가
4. 암호화 없음

**정답**: 2번

**해설**: Split Tunneling은 내부 네트워크 트래픽만 VPN을 통과시키고, 인터넷 트래픽은 직접 연결하여 대역폭을 절약합니다.

---

## 🎯 학습 체크리스트

- [ ] VPN 개념 및 유형 이해
- [ ] IPsec Transport vs Tunnel 모드 차이
- [ ] SSL/TLS VPN 동작 원리
- [ ] VPN 프로토콜 비교 (PPTP, L2TP, IPsec, SSL)
- [ ] OpenVPN 설치 및 설정
- [ ] VPN 보안 강화 방법
- [ ] Split vs Full Tunneling
