# 07. IDS(침입탐지시스템) 및 IPS(침입방지시스템) 원리

## 📋 개요

IDS(Intrusion Detection System)는 네트워크나 시스템의 비정상 활동을 탐지하고 경고하며, IPS(Intrusion Prevention System)는 탐지뿐만 아니라 능동적으로 차단합니다. 시그니처 기반과 이상 탐지 방식이 있습니다.

## 📚 상세 내용

### 1. IDS vs IPS

**구조 비교**:

```mermaid
graph LR
    subgraph "IDS (탐지)"
        I[인터넷] --> R1[라우터]
        R1 --> S1[스위치]
        S1 --> IDS[IDS<br/>모니터링 포트]
        S1 --> Server1[서버]
        
        IDS -.경고.-> Admin1[관리자]
    end
    
    subgraph "IPS (방지)"
        I2[인터넷] --> R2[라우터]
        R2 --> IPS[IPS<br/>인라인 배치]
        IPS -->|정상 트래픽| S2[스위치]
        IPS -.악성 차단.-> X[X]
        S2 --> Server2[서버]
    end
    
    style IDS fill:#fff9c4
    style IPS fill:#c8e6c9
    style X fill:#ffcdd2
```

**차이점**:

| 특성 | IDS | IPS |
|------|-----|-----|
| 배치 | Out-of-band (수동) | In-line (능동) |
| 동작 | 탐지 + 경고 | 탐지 + 차단 |
| 성능 영향 | 없음 | 있음 (지연 발생 가능) |
| False Positive | 경고만 | 정상 트래픽 차단 위험 |
| 대응 | 수동 | 자동 |

### 2. 탐지 방식

**시그니처 기반 vs 이상 탐지**:

```mermaid
graph TB
    subgraph "시그니처 기반 (Signature-based)"
        T1[트래픽] --> DB1[시그니처 DB]
        DB1 -->|매칭| A1[알려진 공격 탐지]
        DB1 -->|불일치| N1[정상]
        
        Note1["장점: 낮은 오탐<br/>단점: 신종 공격 탐지 불가"]
    end
    
    subgraph "이상 탐지 (Anomaly-based)"
        T2[트래픽] --> BL[베이스라인<br/>정상 패턴]
        BL -->|편차 큼| A2[이상 행위 탐지]
        BL -->|정상 범위| N2[정상]
        
        Note2["장점: 신종 공격 탐지<br/>단점: 높은 오탐률"]
    end
    
    style A1 fill:#ffcdd2
    style A2 fill:#ffcdd2
    style N1 fill:#c8e6c9
    style N2 fill:#c8e6c9
```

### 3. Snort 아키텍처

**Snort 구조**:

```mermaid
flowchart TD
    P[패킷 캡처<br/>libpcap] --> D[디코더<br/>Packet Decoder]
    D --> PP[전처리기<br/>Preprocessor]
    PP --> DE[탐지 엔진<br/>Detection Engine]
    DE --> R[룰 체인<br/>Rule Chains]
    R --> O{매칭?}
    O -->|Yes| A[Alert/Log]
    O -->|No| Pass[Pass]
    A --> Out[출력 플러그인<br/>Syslog, DB, File]
    
    style DE fill:#c8e6c9
    style A fill:#ffcdd2
```

**Snort 설치 및 실행**:
```bash
# Snort 설치 (Ubuntu)
sudo apt-get install snort

# 네트워크 인터페이스 스니핑 모드
sudo snort -i eth0 -c /etc/snort/snort.conf

# 패킷 로깅 모드
sudo snort -dev -l /var/log/snort

# IDS 모드
sudo snort -A console -q -c /etc/snort/snort.conf -i eth0
```

### 4. Snort 룰 문법

**기본 구조**:
```
alert tcp any any -> 192.168.1.0/24 80 (msg:"HTTP Traffic"; sid:1000001;)
│     │   │   │   │  │               │  │                   │
│     │   │   │   │  │               │  │                   └─ 룰 ID
│     │   │   │   │  │               │  └─ 메시지
│     │   │   │   │  │               └─ 룰 옵션
│     │   │   │   │  └─ 목적지 포트
│     │   │   │   └─ 방향
│     │   │   └─ 소스 포트
│     │   └─ 소스 IP
│     └─ 프로토콜
└─ 액션 (alert, log, pass, drop)
```

**실전 Snort 룰 예시**:
```bash
# ICMP Ping 탐지
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)

# SQL Injection 탐지
alert tcp any any -> $HOME_NET 80 (msg:"SQL Injection Attempt"; \
    content:"union"; nocase; content:"select"; nocase; sid:1000002; rev:1;)

# SSH Brute Force 탐지
alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force"; \
    flags:S; threshold:type both, track by_src, count 5, seconds 60; \
    sid:1000003; rev:1;)

# Port Scan 탐지
alert tcp any any -> $HOME_NET any (msg:"Port Scan Detected"; \
    flags:S; threshold:type threshold, track by_src, count 20, seconds 10; \
    sid:1000004; rev:1;)

# HTTP Shell Upload 탐지
alert tcp any any -> $HOME_NET 80 (msg:"Possible Web Shell Upload"; \
    content:"POST"; http_method; content:".php"; http_uri; \
    pcre:"/eval\(|base64_decode\(/i"; sid:1000005; rev:1;)
```

**주요 룰 옵션**:

| 옵션 | 설명 | 예시 |
|------|------|------|
| msg | 경고 메시지 | msg:"Attack Detected" |
| sid | 시그니처 ID | sid:1000001 |
| rev | 룰 버전 | rev:1 |
| content | 패킷 내용 매칭 | content:"admin" |
| nocase | 대소문자 무시 | nocase |
| pcre | 정규표현식 | pcre:"/admin.*password/" |
| flags | TCP 플래그 | flags:S (SYN) |
| threshold | 임계값 설정 | threshold:type both, count 10, seconds 60 |
| reference | 참조 정보 | reference:cve,2021-44228 |

### 5. False Positive/Negative

**오탐 유형**:

```mermaid
graph TB
    subgraph "탐지 결과"
        TP["True Positive<br/>실제 공격을 공격으로 탐지<br/>✓ 정확"]
        FP["False Positive<br/>정상을 공격으로 탐지<br/>✗ 오탐"]
        TN["True Negative<br/>정상을 정상으로 판단<br/>✓ 정확"]
        FN["False Negative<br/>공격을 정상으로 판단<br/>✗ 미탐"]
    end
    
    style TP fill:#c8e6c9
    style TN fill:#c8e6c9
    style FP fill:#fff9c4
    style FN fill:#ffcdd2
```

**오탐 감소 방법**:
```bash
# 룰 튜닝
# 1. 임계값 조정
threshold:type threshold, track by_src, count 10, seconds 60

# 2. 화이트리스트 추가
# /etc/snort/rules/white_list.rules
pass ip 192.168.1.100 any -> any any (sid:2000001;)

# 3. 룰 비활성화
# /etc/snort/snort.conf
# include $RULE_PATH/web-attacks.rules  # 주석 처리
```

### 6. HIDS vs NIDS

**배치 위치**:

```mermaid
graph TB
    I[인터넷] --> FW[방화벽]
    FW --> NIDS[NIDS<br/>네트워크 기반]
    NIDS --> SW[스위치]
    SW --> S1[서버 1]
    SW --> S2[서버 2]
    
    S1 --> HIDS1[HIDS<br/>호스트 기반]
    S2 --> HIDS2[HIDS<br/>호스트 기반]
    
    style NIDS fill:#e1f5ff
    style HIDS1 fill:#fff9c4
    style HIDS2 fill:#fff9c4
```

**비교**:

| 특성 | NIDS | HIDS |
|------|------|------|
| 배치 | 네트워크 세그먼트 | 개별 호스트 |
| 탐지 대상 | 네트워크 트래픽 | 시스템 로그, 파일 변경 |
| 암호화 트래픽 | 탐지 불가 | 탐지 가능 |
| 성능 영향 | 없음 | 있음 |
| 예시 | Snort, Suricata | OSSEC, Tripwire |

## 🔗 출처 및 참고자료

1. **도구 문서**:
   - [Snort Official Manual](https://www.snort.org/documents)
   - [Suricata User Guide](https://suricata.io/documentation/)

## 💡 핵심 과제

### 과제 1: Snort 룰 작성
```bash
# /etc/snort/rules/local.rules

# 1. FTP 로그인 시도 탐지
alert tcp any any -> $HOME_NET 21 (msg:"FTP Login Attempt"; \
    content:"USER"; nocase; sid:1000010; rev:1;)

# 2. 대용량 파일 다운로드 탐지
alert tcp $HOME_NET any -> any any (msg:"Large File Download"; \
    dsize:>1000000; sid:1000011; rev:1;)

# 3. DNS 터널링 탐지
alert udp any any -> any 53 (msg:"Possible DNS Tunneling"; \
    dsize:>512; sid:1000012; rev:1;)
```

### 과제 2: Snort 로그 분석
```bash
# Alert 로그 확인
tail -f /var/log/snort/alert

# 통계 분석
cat /var/log/snort/alert | grep "Priority" | sort | uniq -c

# 공격 소스 IP Top 10
grep -oP 'SRC=\K[0-9.]+' /var/log/snort/alert | \
    sort | uniq -c | sort -rn | head -10
```

### 과제 3: IDS 성능 튜닝
```bash
# /etc/snort/snort.conf

# 전처리기 최적화
preprocessor stream5_tcp: policy windows, detect_anomalies

# 룰 최적화
config detection: search-method ac-split

# 로깅 최적화
output unified2: filename snort.log, limit 128
```

## 📝 주요 기출문제

### 문제 1 (빈출)
**문제**: IDS의 오용 탐지(Signature)와 이상 탐지(Anomaly)의 차이는?

1. 오용 탐지는 알려진 공격 패턴 매칭, 이상 탐지는 정상 행위 기준 편차 탐지
2. 오용 탐지가 이상 탐지보다 오탐률이 높다
3. 이상 탐지는 신종 공격 탐지 불가
4. 둘 다 동일한 방식

**정답**: 1번

**해설**: 시그니처 기반은 알려진 공격 패턴을 매칭하고, 이상 탐지는 정상 행위의 베이스라인에서 벗어난 행위를 탐지합니다.

---

### 문제 2 (2024년 기출)
**문제**: IDS와 IPS의 주요 차이점은?

1. IDS는 탐지만, IPS는 차단도 수행
2. IDS가 IPS보다 빠르다
3. IPS는 시그니처 기반만 사용
4. IDS는 네트워크에만 배치 가능

**정답**: 1번

**해설**: IDS는 탐지 후 경고만 하지만, IPS는 인라인으로 배치되어 악성 트래픽을 능동적으로 차단합니다.

---

### 문제 3 (2023년 기출)
**문제**: Snort 룰에서 'content' 옵션의 역할은?

1. 패킷 크기 검사
2. 패킷 내용 매칭
3. 소스 IP 검사
4. 포트 번호 검사

**정답**: 2번

**해설**: content 옵션은 패킷의 페이로드에서 특정 문자열을 검색합니다.

---

### 문제 4 (2022년 기출)
**문제**: False Positive의 의미는?

1. 공격을 정상으로 판단
2. 정상을 공격으로 판단
3. 공격을 공격으로 판단
4. 정상을 정상으로 판단

**정답**: 2번

**해설**: False Positive(오탐)는 정상적인 트래픽을 공격으로 잘못 탐지하는 것입니다.

---

### 문제 5 (2024년 기출)
**문제**: NIDS와 HIDS의 차이점으로 옳은 것은?

1. NIDS는 네트워크 트래픽, HIDS는 호스트 로그 분석
2. NIDS가 HIDS보다 성능 영향이 크다
3. HIDS는 암호화 트래픽 탐지 불가
4. NIDS는 개별 서버에 설치

**정답**: 1번

**해설**: NIDS는 네트워크 세그먼트의 트래픽을 분석하고, HIDS는 개별 호스트의 로그와 파일 변경을 모니터링합니다.

---

## 🎯 학습 체크리스트

- [ ] IDS와 IPS의 차이점 이해
- [ ] 시그니처 기반 vs 이상 탐지 비교
- [ ] Snort 룰 문법 숙달
- [ ] False Positive/Negative 개념
- [ ] NIDS vs HIDS 차이
- [ ] Snort 설치 및 운영
- [ ] 룰 튜닝 및 최적화
