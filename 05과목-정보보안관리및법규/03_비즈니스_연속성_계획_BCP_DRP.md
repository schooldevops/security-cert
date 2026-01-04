# 03. 비즈니스 연속성 계획 (BCP/DRP)

## 📋 개요

BCP(Business Continuity Plan)는 재해 발생 시 비즈니스 연속성을 보장하는 계획이며, DRP(Disaster Recovery Plan)는 IT 시스템 복구 계획입니다.

## 📚 상세 내용

### 1. BCP vs DRP

```mermaid
graph TB
    Disaster[재해 발생]
    
    Disaster --> BCP[BCP<br/>비즈니스 연속성 계획]
    Disaster --> DRP[DRP<br/>재해 복구 계획]
    
    BCP --> B1[비즈니스 프로세스 유지]
    BCP --> B2[핵심 업무 지속]
    BCP --> B3[고객 서비스 유지]
    
    DRP --> D1[IT 시스템 복구]
    DRP --> D2[데이터 복구]
    DRP --> D3[인프라 복구]
    
    style BCP fill:#c8e6c9
    style DRP fill:#fff9c4
```

### 2. 재해 복구 시스템 유형

**복구 사이트 분류**:

| 유형 | 설명 | 복구 시간 | 비용 | 데이터 손실 |
|------|------|----------|------|------------|
| Mirror Site | 실시간 동기화, 즉시 전환 | 0시간 | 매우 높음 | 없음 |
| Hot Site | 완전 구축, 빠른 전환 | 수 시간 | 높음 | 최소 |
| Warm Site | 부분 구축, 중간 전환 | 수 일 | 중간 | 일부 |
| Cold Site | 공간만 확보, 느린 전환 | 수 주 | 낮음 | 상당 |

```mermaid
graph LR
    Mirror[Mirror Site<br/>실시간 동기화<br/>RTO: 0시간<br/>RPO: 0]
    Hot[Hot Site<br/>완전 구축<br/>RTO: 수시간<br/>RPO: 최소]
    Warm[Warm Site<br/>부분 구축<br/>RTO: 수일<br/>RPO: 일부]
    Cold[Cold Site<br/>공간만<br/>RTO: 수주<br/>RPO: 상당]
    
    Mirror -->|비용 증가| Hot
    Hot -->|비용 증가| Warm
    Warm -->|비용 증가| Cold
    
    style Mirror fill:#c8e6c9
    style Hot fill:#fff9c4
    style Warm fill:#ffe0b2
    style Cold fill:#ffcdd2
```

### 3. RPO와 RTO

**RPO (Recovery Point Objective)**:
- 복구 시점 목표
- 데이터 손실 허용 범위
- 백업 주기 결정

**RTO (Recovery Time Objective)**:
- 복구 시간 목표
- 서비스 중단 허용 시간
- 복구 전략 결정

```python
def calculate_backup_strategy(rpo_hours, rto_hours):
    """
    RPO/RTO 기반 백업 전략 수립
    """
    strategies = []
    
    # RPO 기반 백업 주기
    if rpo_hours <= 1:
        strategies.append("실시간 복제 (Replication)")
    elif rpo_hours <= 4:
        strategies.append("증분 백업 (4시간 주기)")
    elif rpo_hours <= 24:
        strategies.append("증분 백업 (일 1회)")
    else:
        strategies.append("전체 백업 (주 1회)")
    
    # RTO 기반 복구 사이트
    if rto_hours <= 1:
        site_type = "Mirror Site"
    elif rto_hours <= 24:
        site_type = "Hot Site"
    elif rto_hours <= 72:
        site_type = "Warm Site"
    else:
        site_type = "Cold Site"
    
    return {
        "RPO": f"{rpo_hours}시간",
        "RTO": f"{rto_hours}시간",
        "백업전략": strategies,
        "복구사이트": site_type
    }

# 예시
result = calculate_backup_strategy(rpo_hours=4, rto_hours=12)
print(f"백업 전략: {result}")
```

### 4. 백업 전략

**백업 유형**:
```python
backup_types = {
    "전체 백업 (Full Backup)": {
        "설명": "모든 데이터 백업",
        "장점": "복구 간단, 빠른 복구",
        "단점": "시간 오래 걸림, 저장 공간 많이 필요",
        "주기": "주 1회"
    },
    "증분 백업 (Incremental Backup)": {
        "설명": "마지막 백업 이후 변경된 데이터만",
        "장점": "빠른 백업, 저장 공간 절약",
        "단점": "복구 시간 오래 걸림",
        "주기": "일 1회"
    },
    "차등 백업 (Differential Backup)": {
        "설명": "마지막 전체 백업 이후 변경된 데이터",
        "장점": "증분보다 빠른 복구",
        "단점": "증분보다 많은 저장 공간",
        "주기": "일 1회"
    }
}

for backup_type, details in backup_types.items():
    print(f"\n{backup_type}")
    for key, value in details.items():
        print(f"  {key}: {value}")
```

### 5. BCP 수립 절차

```mermaid
flowchart TD
    Start[BCP 수립 시작] --> BIA[1. 업무영향분석<br/>BIA]
    BIA --> Critical[2. 핵심 업무 식별<br/>우선순위 결정]
    Critical --> Strategy[3. 복구 전략 수립<br/>RPO/RTO 설정]
    Strategy --> Plan[4. BCP 문서 작성<br/>절차 수립]
    Plan --> Test[5. 훈련 및 테스트<br/>시뮬레이션]
    Test --> Review[6. 검토 및 개선<br/>정기 업데이트]
    Review --> Start
    
    style BIA fill:#c8e6c9
    style Test fill:#fff9c4
```

### 6. 업무영향분석 (BIA)

```python
def business_impact_analysis(business_process, max_downtime, financial_impact):
    """
    업무영향분석 (BIA) 수행
    """
    # 중요도 분류
    if max_downtime <= 4 and financial_impact >= 100000000:
        criticality = "매우 중요"
        priority = 1
    elif max_downtime <= 24 and financial_impact >= 10000000:
        criticality = "중요"
        priority = 2
    elif max_downtime <= 72:
        criticality = "보통"
        priority = 3
    else:
        criticality = "낮음"
        priority = 4
    
    return {
        "업무": business_process,
        "최대허용중단시간": f"{max_downtime}시간",
        "재무영향": f"{financial_impact:,}원",
        "중요도": criticality,
        "우선순위": priority
    }

# 예시
processes = [
    ("온라인 결제 시스템", 1, 500000000),
    ("고객 지원 시스템", 24, 50000000),
    ("내부 메일 시스템", 72, 5000000)
]

print("=== 업무영향분석 결과 ===\n")
for process, downtime, impact in processes:
    result = business_impact_analysis(process, downtime, impact)
    print(f"{result['업무']}")
    print(f"  중요도: {result['중요도']} (우선순위: {result['우선순위']})")
    print(f"  MTPD: {result['최대허용중단시간']}")
    print()
```

## 🔗 출처 및 참고자료

1. **국제 표준**:
   - [ISO 22301 - 비즈니스 연속성](https://www.iso.org/)
   - [ISO 27031 - ICT 재해복구](https://www.iso.org/)

## 💡 핵심 과제

### 과제 1: DRP 문서 작성
```markdown
# 재해 복구 계획 (DRP)

## 1. 목적
재해 발생 시 IT 시스템을 신속히 복구하여 비즈니스 연속성 보장

## 2. 적용 범위
- 대상 시스템: 핵심 업무 시스템
- 복구 사이트: Hot Site (서울 → 부산)

## 3. 복구 목표
- RPO: 4시간
- RTO: 12시간

## 4. 복구 절차
1. 재해 선포
2. 복구팀 소집
3. 백업 데이터 확인
4. 복구 사이트 활성화
5. 시스템 복구
6. 서비스 전환
7. 정상화 확인

## 5. 연락처
- DRP 책임자: 홍길동 (010-1234-5678)
- 복구팀장: 김철수 (010-2345-6789)
```

### 과제 2: 백업 스크립트
```bash
#!/bin/bash
# 백업 스크립트

BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
SOURCE_DIR="/data"

# 전체 백업 (일요일)
if [ $(date +%u) -eq 7 ]; then
    echo "전체 백업 시작"
    tar -czf $BACKUP_DIR/full_$DATE.tar.gz $SOURCE_DIR
    
# 증분 백업 (평일)
else
    echo "증분 백업 시작"
    tar -czf $BACKUP_DIR/inc_$DATE.tar.gz \
        --newer-mtime="1 day ago" $SOURCE_DIR
fi

# 30일 이상 된 백업 삭제
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "백업 완료: $(date)"
```

### 과제 3: 복구 테스트
```python
def disaster_recovery_test(test_type, success_criteria):
    """
    재해 복구 테스트
    """
    test_results = {
        "테스트 유형": test_type,
        "성공 기준": success_criteria,
        "테스트 일시": "2024-01-15 14:00",
        "참여 인원": 15,
        "테스트 시나리오": [
            "1. 주 데이터센터 장애 시뮬레이션",
            "2. 복구 사이트로 전환",
            "3. 백업 데이터 복구",
            "4. 서비스 정상화 확인"
        ],
        "결과": "성공",
        "복구 소요 시간": "10시간 30분",
        "개선 사항": [
            "복구 절차 문서 업데이트",
            "복구팀 추가 교육 필요"
        ]
    }
    
    return test_results

# 테스트 수행
result = disaster_recovery_test(
    test_type="전체 복구 테스트",
    success_criteria="RTO 12시간 이내 복구"
)

print(f"테스트 결과: {result}")
```

## 📝 주요 기출문제

### 문제 1 (2020년 기출)
**문제**: 재해 복구 시스템의 유형 중 복구 시간이 가장 빠른 것은?

1. Cold Site
2. Warm Site
3. Hot Site
4. Mirror Site

**정답**: 4번

**해설**: Mirror Site는 실시간 동기화로 즉시 전환 가능하여 가장 빠릅니다.

---

### 문제 2 (2024년 기출)
**문제**: RPO의 의미는?

1. Recovery Time Objective
2. Recovery Point Objective
3. Recovery Process Objective
4. Recovery Plan Objective

**정답**: 2번

**해설**: RPO(Recovery Point Objective)는 복구 시점 목표로, 데이터 손실 허용 범위를 의미합니다.

---

### 문제 3 (2023년 기출)
**문제**: BCP와 DRP의 차이는?

1. BCP는 비즈니스, DRP는 IT 시스템
2. 둘 다 동일
3. BCP만 필요
4. DRP만 필요

**정답**: 1번

**해설**: BCP는 비즈니스 연속성 계획이고, DRP는 IT 시스템 재해 복구 계획입니다.

---

### 문제 4 (2024년 기출)
**문제**: 증분 백업의 특징은?

1. 모든 데이터 백업
2. 마지막 백업 이후 변경된 데이터만
3. 마지막 전체 백업 이후 변경된 데이터
4. 백업 안 함

**정답**: 2번

**해설**: 증분 백업은 마지막 백업(전체 또는 증분) 이후 변경된 데이터만 백업합니다.

---

### 문제 5 (2023년 기출)
**문제**: BIA(Business Impact Analysis)의 목적은?

1. 백업 수행
2. 핵심 업무 식별 및 우선순위 결정
3. 복구 수행
4. 테스트 수행

**정답**: 2번

**해설**: BIA는 업무영향분석으로, 핵심 업무를 식별하고 복구 우선순위를 결정합니다.

---

## 🎯 학습 체크리스트

- [ ] BCP vs DRP 차이
- [ ] Mirror/Hot/Warm/Cold Site
- [ ] RPO와 RTO 개념
- [ ] 백업 유형 (전체/증분/차등)
- [ ] BIA 수행 방법
- [ ] DRP 문서 작성
- [ ] 복구 테스트
