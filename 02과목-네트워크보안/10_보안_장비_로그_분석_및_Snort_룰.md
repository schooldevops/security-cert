# 10. 보안 장비 로그 분석 및 Snort 룰 작성

## 📋 개요

보안 장비의 로그를 분석하고 Snort 룰을 작성하는 것은 침입 탐지 및 사고 대응의 핵심입니다. 로그 패턴 분석, Snort 룰 문법, 이벤트 대응 절차를 이해해야 합니다.

## 📚 상세 내용

### 1. Snort 룰 구조 (상세)

**룰 헤더와 옵션**:

```mermaid
flowchart LR
    R[Snort 룰] --> H[룰 헤더]
    R --> O[룰 옵션]
    
    H --> A[액션<br/>alert/log/pass/drop]
    H --> P[프로토콜<br/>tcp/udp/icmp/ip]
    H --> S[소스<br/>IP:Port]
    H --> D[방향<br/>→ / ↔]
    H --> Dest[목적지<br/>IP:Port]
    
    O --> M[메시지<br/>msg]
    O --> C[콘텐츠<br/>content]
    O --> F[플래그<br/>flags]
    O --> SID[시그니처 ID<br/>sid]
    
    style A fill:#c8e6c9
    style O fill:#fff9c4
```

**전체 룰 예시**:
```bash
alert tcp $EXTERNAL_NET any -> $HOME_NET 80 \
    (msg:"HTTP SQL Injection Attempt"; \
     flow:to_server,established; \
     content:"union"; nocase; \
     content:"select"; nocase; distance:0; \
     pcre:"/union.{1,100}select/i"; \
     classtype:web-application-attack; \
     sid:1000100; rev:2; \
     reference:url,owasp.org/sql-injection; \
     priority:1; \
     metadata:service http, policy security-ips alert;)
```

### 2. Snort 룰 옵션 상세

**주요 옵션 분류**:

```mermaid
graph TB
    Options[Snort 룰 옵션]
    
    Options --> General[일반 옵션]
    Options --> Payload[페이로드 옵션]
    Options --> NonPayload[비페이로드 옵션]
    Options --> Post[후처리 옵션]
    
    General --> msg[msg: 메시지]
    General --> sid[sid: 시그니처 ID]
    General --> rev[rev: 버전]
    General --> classtype[classtype: 분류]
    
    Payload --> content[content: 내용 매칭]
    Payload --> nocase[nocase: 대소문자 무시]
    Payload --> pcre[pcre: 정규표현식]
    Payload --> depth[depth: 검색 깊이]
    Payload --> offset[offset: 시작 위치]
    Payload --> distance[distance: 상대 거리]
    
    NonPayload --> flags[flags: TCP 플래그]
    NonPayload --> flow[flow: 흐름 방향]
    NonPayload --> ttl[ttl: TTL 값]
    NonPayload --> itype[itype: ICMP 타입]
    
    Post --> threshold[threshold: 임계값]
    Post --> detection_filter[detection_filter: 탐지 필터]
    
    style content fill:#c8e6c9
    style pcre fill:#c8e6c9
    style flags fill:#c8e6c9
```

### 3. 실전 Snort 룰 작성

**웹 공격 탐지**:
```bash
# SQL Injection 탐지
alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS \
    (msg:"SQL Injection - UNION SELECT"; \
     flow:to_server,established; \
     content:"union"; nocase; \
     content:"select"; nocase; within:100; \
     pcre:"/union\s+(all\s+)?select/i"; \
     classtype:web-application-attack; \
     sid:1000200; rev:1;)

# XSS 공격 탐지
alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS \
    (msg:"XSS Attack - Script Tag"; \
     flow:to_server,established; \
     content:"<script"; nocase; http_uri; \
     pcre:"/<script[^>]*>/i"; \
     classtype:web-application-attack; \
     sid:1000201; rev:1;)

# Command Injection 탐지
alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS \
    (msg:"Command Injection Attempt"; \
     flow:to_server,established; \
     content:"|3B|"; http_uri;  # 세미콜론 (;)
     pcre:"/;(cat|ls|wget|curl|nc)/i"; \
     classtype:web-application-attack; \
     sid:1000202; rev:1;)
```

**네트워크 공격 탐지**:
```bash
# Port Scan 탐지
alert tcp any any -> $HOME_NET any \
    (msg:"Port Scan - SYN Scan Detected"; \
     flags:S; \
     threshold:type threshold, track by_src, count 20, seconds 10; \
     classtype:attempted-recon; \
     sid:1000300; rev:1;)

# DDoS 탐지
alert tcp any any -> $HOME_NET 80 \
    (msg:"Possible HTTP Flood"; \
     flow:to_server,established; \
     content:"GET"; http_method; \
     threshold:type threshold, track by_src, count 100, seconds 10; \
     classtype:attempted-dos; \
     sid:1000301; rev:1;)

# DNS Tunneling 탐지
alert udp any any -> any 53 \
    (msg:"Possible DNS Tunneling"; \
     dsize:>512; \
     threshold:type threshold, track by_src, count 10, seconds 60; \
     classtype:policy-violation; \
     sid:1000302; rev:1;)
```

**악성코드 탐지**:
```bash
# Reverse Shell 탐지
alert tcp $HOME_NET any -> $EXTERNAL_NET any \
    (msg:"Possible Reverse Shell - /bin/sh"; \
     flow:to_server,established; \
     content:"/bin/sh"; \
     classtype:trojan-activity; \
     sid:1000400; rev:1;)

# Ransomware 행위 탐지
alert tcp $HOME_NET any -> $EXTERNAL_NET any \
    (msg:"Possible Ransomware - Bitcoin Address"; \
     flow:to_server,established; \
     pcre:"/[13][a-km-zA-HJ-NP-Z1-9]{25,34}/"; \
     classtype:trojan-activity; \
     sid:1000401; rev:1;)
```

### 4. 로그 분석 프로세스

**로그 분석 워크플로우**:

```mermaid
flowchart TD
    Start[로그 수집] --> Parse[로그 파싱]
    Parse --> Filter[필터링]
    Filter --> Correlate[상관 분석]
    Correlate --> Detect{위협 탐지?}
    
    Detect -->|Yes| Alert[경고 생성]
    Detect -->|No| Archive[아카이브]
    
    Alert --> Investigate[조사]
    Investigate --> Respond[대응]
    Respond --> Report[보고서 작성]
    
    Archive --> End[저장]
    Report --> End
    
    style Detect fill:#fff9c4
    style Alert fill:#ffcdd2
    style Respond fill:#c8e6c9
```

**Snort 로그 분석**:
```bash
# Alert 로그 확인
tail -f /var/log/snort/alert

# 우선순위별 통계
cat /var/log/snort/alert | grep "Priority" | \
    awk '{print $NF}' | sort | uniq -c | sort -rn

# 공격 유형별 통계
cat /var/log/snort/alert | grep "Classification" | \
    cut -d: -f2 | sort | uniq -c | sort -rn

# 공격 소스 IP Top 10
grep -oP '\d+\.\d+\.\d+\.\d+:\d+ ->' /var/log/snort/alert | \
    cut -d: -f1 | sort | uniq -c | sort -rn | head -10

# 특정 시그니처 검색
grep "sid:1000100" /var/log/snort/alert
```

### 5. 로그 관리 및 SIEM 연동

**로그 중앙 집중화**:

```mermaid
graph TB
    subgraph "로그 소스"
        FW[방화벽]
        IDS[IDS/IPS]
        Web[웹 서버]
        DB[데이터베이스]
        OS[OS 로그]
    end
    
    subgraph "로그 수집"
        Syslog[Syslog Server]
        Filebeat[Filebeat]
    end
    
    subgraph "SIEM"
        ELK[ELK Stack<br/>Elasticsearch<br/>Logstash<br/>Kibana]
        Splunk[Splunk]
    end
    
    FW --> Syslog
    IDS --> Syslog
    Web --> Filebeat
    DB --> Filebeat
    OS --> Syslog
    
    Syslog --> ELK
    Filebeat --> ELK
    Syslog --> Splunk
    
    style ELK fill:#c8e6c9
```

**Snort → Syslog 연동**:
```bash
# /etc/snort/snort.conf
output alert_syslog: LOG_AUTH LOG_ALERT

# rsyslog 설정 (/etc/rsyslog.conf)
# Snort 로그를 원격 서버로 전송
*.* @@192.168.1.100:514

# 재시작
systemctl restart rsyslog
```

### 6. 이벤트 대응 절차

**인시던트 대응 단계**:

```mermaid
flowchart LR
    D[탐지<br/>Detection] --> A[분석<br/>Analysis]
    A --> C[격리<br/>Containment]
    C --> E[제거<br/>Eradication]
    E --> R[복구<br/>Recovery]
    R --> L[교훈<br/>Lessons Learned]
    
    style D fill:#fff9c4
    style A fill:#fff9c4
    style C fill:#ffcdd2
    style E fill:#ffcdd2
    style R fill:#c8e6c9
    style L fill:#e1f5ff
```

## 🔗 출처 및 참고자료

1. **Snort 문서**:
   - [Snort Rule Writing Guide](https://www.snort.org/documents)
   - [Snort Community Rules](https://www.snort.org/downloads)

2. **SIEM 도구**:
   - [ELK Stack](https://www.elastic.co/)
   - [Splunk](https://www.splunk.com/)

## 💡 핵심 과제

### 과제 1: 커스텀 Snort 룰 작성
```bash
# /etc/snort/rules/local.rules

# SSH Brute Force 탐지
alert tcp any any -> $HOME_NET 22 \
    (msg:"SSH Brute Force Attack"; \
     flow:to_server,established; \
     content:"SSH"; \
     threshold:type both, track by_src, count 5, seconds 60; \
     sid:2000001; rev:1;)

# 대용량 데이터 유출 탐지
alert tcp $HOME_NET any -> $EXTERNAL_NET any \
    (msg:"Large Data Exfiltration"; \
     dsize:>1000000; \
     threshold:type threshold, track by_src, count 10, seconds 60; \
     sid:2000002; rev:1;)
```

### 과제 2: 로그 분석 스크립트
```bash
#!/bin/bash
# snort_log_analyzer.sh

LOG_FILE="/var/log/snort/alert"

echo "=== Snort 로그 분석 ==="
echo "분석 시간: $(date)"
echo ""

echo "1. 총 경고 수:"
grep -c "Priority" $LOG_FILE

echo -e "\n2. 우선순위별 통계:"
grep "Priority" $LOG_FILE | awk '{print $NF}' | \
    sort | uniq -c | sort -rn

echo -e "\n3. 공격 유형 Top 5:"
grep "Classification" $LOG_FILE | cut -d: -f2 | \
    sort | uniq -c | sort -rn | head -5

echo -e "\n4. 공격 소스 IP Top 10:"
grep -oP '\d+\.\d+\.\d+\.\d+:\d+ ->' $LOG_FILE | \
    cut -d: -f1 | sort | uniq -c | sort -rn | head -10
```

### 과제 3: Snort 성능 튜닝
```bash
# /etc/snort/snort.conf

# 전처리기 최적화
preprocessor stream5_tcp: policy windows, \
    detect_anomalies, require_3whs 180, \
    overlap_limit 10, small_segments 3 bytes 150

# 룰 최적화
config detection: search-method ac-split
config detection: max-pattern-len 20

# 로깅 최적화
output unified2: filename snort.log, limit 128, nostamp

# 메모리 최적화
config pcre_match_limit: 3500
config pcre_match_limit_recursion: 1500
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: Snort 룰에서 'sid' 옵션의 역할은?

1. 소스 IP 지정
2. 시그니처 ID 지정
3. 서비스 포트 지정
4. 심각도 지정

**정답**: 2번

**해설**: sid(Signature ID)는 각 Snort 룰을 고유하게 식별하는 번호입니다.

---

### 문제 2 (2023년 기출)
**문제**: Snort 룰에서 'content' 옵션과 함께 사용하여 대소문자를 구분하지 않게 하는 옵션은?

1. nocase
2. case
3. ignore
4. insensitive

**정답**: 1번

**해설**: nocase 옵션은 content 매칭 시 대소문자를 구분하지 않습니다.

---

### 문제 3 (2022년 기출)
**문제**: Snort에서 threshold 옵션의 용도는?

1. 패킷 크기 제한
2. 일정 횟수 이상 발생 시에만 경고
3. 암호화 강도 설정
4. 로그 파일 크기 제한

**정답**: 2번

**해설**: threshold는 특정 조건이 일정 횟수 이상 발생할 때만 경고를 생성하여 오탐을 줄입니다.

---

### 문제 4 (2024년 기출)
**문제**: Snort 룰의 액션(Action) 유형이 아닌 것은?

1. alert
2. log
3. pass
4. encrypt

**정답**: 4번

**해설**: Snort 룰의 액션은 alert, log, pass, drop, reject 등이 있으며, encrypt는 액션이 아닙니다.

---

### 문제 5 (2023년 기출)
**문제**: SIEM의 주요 기능이 아닌 것은?

1. 로그 수집 및 중앙 집중화
2. 상관 분석
3. 실시간 모니터링
4. 데이터베이스 암호화

**정답**: 4번

**해설**: SIEM은 로그 수집, 상관 분석, 실시간 모니터링, 경고 생성 등을 수행하지만, 데이터베이스 암호화는 별도의 보안 기능입니다.

---

## 🎯 학습 체크리스트

- [ ] Snort 룰 구조 완벽 이해
- [ ] 주요 룰 옵션 (content, pcre, flags, threshold) 숙달
- [ ] 실전 룰 작성 능력
- [ ] 로그 분석 및 패턴 인식
- [ ] SIEM 연동 방법
- [ ] 인시던트 대응 절차
- [ ] 성능 튜닝 및 최적화
