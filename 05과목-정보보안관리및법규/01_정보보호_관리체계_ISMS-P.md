# 01. 정보보호 관리체계 (ISMS-P)

## 📋 개요

ISMS-P(Information Security Management System - Personal information & information security management system)는 정보보호 및 개인정보보호 관리체계 인증 제도입니다.

## 📚 상세 내용

### 1. ISMS-P 개요

```mermaid
graph TB
    ISMS[ISMS-P<br/>정보보호 및 개인정보보호<br/>관리체계]
    
    ISMS --> Info[정보보호 관리체계<br/>ISMS]
    ISMS --> Privacy[개인정보보호 관리체계<br/>PIMS]
    
    Info --> I1[정보자산 보호]
    Info --> I2[보안 사고 예방]
    Info --> I3[지속적 개선]
    
    Privacy --> P1[개인정보 보호]
    Privacy --> P2[프라이버시 강화]
    Privacy --> P3[법적 준수]
    
    style ISMS fill:#c8e6c9
    style Info fill:#fff9c4
    style Privacy fill:#e1f5ff
```

### 2. ISMS-P 인증 대상

**의무 인증 대상**:
- 정보통신서비스 부문 전년도 매출액 100억 원 이상
- 전년도 말 기준 직전 3개월간 일일평균 이용자 수 100만 명 이상
- 정보통신서비스 부문 전년도 매출액 100억 원 이상이면서 정보통신서비스 이용자 수 100만 명 이상

**권장 인증 대상**:
- 공공기관
- 의료기관
- 금융기관
- 중요 정보통신기반시설

### 3. ISMS-P 인증 기준

**5개 영역, 16개 통제항목, 102개 세부 통제항목**:

```mermaid
graph TB
    ISMS[ISMS-P 인증 기준]
    
    ISMS --> A1[1. 관리체계 수립 및 운영<br/>4개 항목]
    ISMS --> A2[2. 보호대책 요구사항<br/>13개 항목]
    ISMS --> A3[3. 개인정보 처리 단계별<br/>요구사항<br/>8개 항목]
    ISMS --> A4[4. 정보보호 대책<br/>64개 항목]
    ISMS --> A5[5. 개인정보보호 대책<br/>22개 항목]
    
    A1 --> A11[관리체계 기반 마련]
    A1 --> A12[위험 관리]
    A1 --> A13[관리체계 운영]
    A1 --> A14[관리체계 점검 및 개선]
    
    style ISMS fill:#c8e6c9
```

### 4. 인증 절차

```mermaid
sequenceDiagram
    participant C as 인증 신청 기업
    participant K as KISA<br/>(한국인터넷진흥원)
    participant A as 인증기관
    
    C->>K: 1. 인증 신청
    K->>A: 2. 심사원 배정
    
    A->>C: 3. 사전 심사<br/>(문서 검토)
    C->>A: 4. 문서 제출
    
    A->>C: 5. 본 심사<br/>(현장 심사)
    C->>A: 6. 증적 제시
    
    A->>K: 7. 심사 결과 보고
    K->>K: 8. 인증위원회 심의
    
    K->>C: 9. 인증서 발급<br/>(유효기간 3년)
    
    Note over C,K: 사후 관리<br/>매년 갱신 심사
```

### 5. 주요 심사 항목

**1.1 관리체계 기반 마련**:
- 경영진 의지 및 조직 구성
- 정보보호 정책 수립
- 범위 설정
- 조직 및 책임

**1.2 위험 관리**:
- 정보자산 식별
- 위험 평가
- 위험 처리 계획
- 보호대책 선정

**1.3 관리체계 운영**:
- 보호대책 구현
- 운영 현황 점검
- 법적 요구사항 준수

**1.4 관리체계 점검 및 개선**:
- 내부 심사
- 경영진 검토
- 지속적 개선

### 6. 결함 사례 및 조치

**결함 등급**:
- **중대한 결함**: 즉시 시정 필요
- **경미한 결함**: 일정 기간 내 시정

**주요 결함 사례**:

| 결함 유형 | 사례 | 조치 방안 |
|----------|------|----------|
| 정책 미수립 | 정보보호 정책 부재 | 정책 문서 작성 및 승인 |
| 위험 평가 미흡 | 자산 식별 누락 | 전체 자산 재조사 |
| 접근통제 미흡 | 권한 관리 부재 | 접근권한 관리 절차 수립 |
| 교육 미실시 | 임직원 교육 누락 | 연간 교육 계획 수립 |
| 로그 관리 미흡 | 로그 보관 기간 미준수 | 로그 관리 시스템 구축 |

### 7. ISMS-P 체크리스트 예시

```python
# ISMS-P 자가 진단 체크리스트
checklist = {
    "1.1.1 경영진의 참여": {
        "질문": "최고경영자가 정보보호 및 개인정보보호 정책을 승인하였는가?",
        "증적": ["정책 승인 문서", "경영진 회의록"],
        "준수": True
    },
    "1.2.1 정보자산 식별": {
        "질문": "조직의 모든 정보자산을 식별하고 목록을 작성하였는가?",
        "증적": ["자산 목록", "자산 분류 기준"],
        "준수": True
    },
    "2.1.1 정책의 유지관리": {
        "질문": "정보보호 정책을 정기적으로 검토하고 개정하는가?",
        "증적": ["정책 개정 이력", "검토 회의록"],
        "준수": False  # 결함
    }
}

def generate_report(checklist):
    """ISMS-P 자가 진단 보고서 생성"""
    total = len(checklist)
    compliant = sum(1 for item in checklist.values() if item["준수"])
    
    print(f"총 항목: {total}")
    print(f"준수 항목: {compliant}")
    print(f"미준수 항목: {total - compliant}")
    print(f"준수율: {compliant/total*100:.1f}%")
    
    # 미준수 항목 출력
    print("\n미준수 항목:")
    for key, value in checklist.items():
        if not value["준수"]:
            print(f"- {key}: {value['질문']}")

generate_report(checklist)
```

## 🔗 출처 및 참고자료

1. **법령 및 고시**:
   - [정보통신망법 제47조](https://www.law.go.kr/)
   - [ISMS-P 인증 기준](https://isms.kisa.or.kr/)

2. **참고 사이트**:
   - [한국인터넷진흥원 ISMS-P](https://isms.kisa.or.kr/)

## 💡 핵심 과제

### 과제 1: 정보보호 정책 수립
```markdown
# 정보보호 정책 (예시)

## 1. 목적
본 정책은 조직의 정보자산을 보호하고 정보보호 관리체계를 수립·운영하기 위함

## 2. 적용 범위
- 대상: 전 임직원, 협력업체
- 범위: 모든 정보자산

## 3. 정보보호 원칙
- 기밀성(Confidentiality): 인가된 사용자만 접근
- 무결성(Integrity): 정보의 정확성 및 완전성 보장
- 가용성(Availability): 필요 시 정보 이용 가능

## 4. 책임과 역할
- CISO: 정보보호 총괄
- 정보보호 담당자: 정책 이행 및 점검
- 임직원: 정책 준수

## 5. 정책 위반 시 조치
- 경고, 징계, 손해배상 청구 등
```

### 과제 2: 위험 평가 수행
```python
def risk_assessment(asset, threat, vulnerability, impact, likelihood):
    """위험 평가"""
    # 위험도 = 영향도 × 발생 가능성
    risk_level = impact * likelihood
    
    # 위험 등급 결정
    if risk_level >= 15:
        risk_grade = "상"
    elif risk_level >= 8:
        risk_grade = "중"
    else:
        risk_grade = "하"
    
    return {
        "자산": asset,
        "위협": threat,
        "취약점": vulnerability,
        "영향도": impact,
        "발생가능성": likelihood,
        "위험도": risk_level,
        "위험등급": risk_grade
    }

# 예시
result = risk_assessment(
    asset="고객 DB 서버",
    threat="SQL Injection 공격",
    vulnerability="입력값 검증 미흡",
    impact=5,  # 1-5 척도
    likelihood=4  # 1-5 척도
)

print(f"위험 평가 결과: {result}")
```

### 과제 3: 내부 심사 체크리스트
```python
internal_audit_checklist = [
    {
        "영역": "관리체계 수립",
        "항목": "정보보호 정책 수립",
        "점검 내용": "정책이 최신 상태로 유지되는가?",
        "점검 방법": "정책 문서 확인",
        "결과": "적합"
    },
    {
        "영역": "위험 관리",
        "항목": "위험 평가 수행",
        "점검 내용": "연 1회 이상 위험 평가를 수행하는가?",
        "점검 방법": "위험 평가 보고서 확인",
        "결과": "부적합"
    }
]

def conduct_internal_audit(checklist):
    """내부 심사 수행"""
    for item in checklist:
        print(f"[{item['영역']}] {item['항목']}")
        print(f"  점검: {item['점검 내용']}")
        print(f"  결과: {item['결과']}")
        print()

conduct_internal_audit(internal_audit_checklist)
```

## 📝 주요 기출문제

### 문제 1 (2023년 기출)
**문제**: ISMS-P 인증 유효기간은?

1. 1년
2. 2년
3. 3년
4. 5년

**정답**: 3번

**해설**: ISMS-P 인증 유효기간은 3년이며, 매년 사후 관리 심사를 받아야 합니다.

---

### 문제 2 (2024년 기출)
**문제**: ISMS-P 의무 인증 대상 기준은?

1. 매출액 50억 원 이상
2. 매출액 100억 원 이상
3. 매출액 500억 원 이상
4. 모든 기업

**정답**: 2번

**해설**: 정보통신서비스 부문 전년도 매출액 100억 원 이상 또는 이용자 수 100만 명 이상이 의무 대상입니다.

---

### 문제 3 (2023년 기출)
**문제**: ISMS-P 인증 기준의 5개 영역이 아닌 것은?

1. 관리체계 수립 및 운영
2. 보호대책 요구사항
3. 개인정보 처리 단계별 요구사항
4. 네트워크 보안

**정답**: 4번

**해설**: ISMS-P는 관리체계, 보호대책, 개인정보 처리, 정보보호 대책, 개인정보보호 대책 5개 영역으로 구성됩니다.

---

### 문제 4 (2024년 기출)
**문제**: ISMS-P 심사 시 중대한 결함의 조치 기한은?

1. 즉시
2. 1개월 이내
3. 3개월 이내
4. 6개월 이내

**정답**: 1번

**해설**: 중대한 결함은 즉시 시정해야 하며, 경미한 결함은 일정 기간 내 시정이 가능합니다.

---

### 문제 5 (2023년 기출)
**문제**: ISMS-P 관리체계의 PDCA 사이클 순서는?

1. Plan → Do → Check → Act
2. Do → Plan → Check → Act
3. Check → Plan → Do → Act
4. Act → Plan → Do → Check

**정답**: 1번

**해설**: PDCA는 계획(Plan) → 실행(Do) → 점검(Check) → 조치(Act) 순서로 진행됩니다.

---

## 🎯 학습 체크리스트

- [ ] ISMS-P 개념 및 목적
- [ ] 인증 대상 기준
- [ ] 5개 영역 16개 통제항목
- [ ] 인증 절차 이해
- [ ] 주요 결함 사례
- [ ] PDCA 사이클
- [ ] 내부 심사 방법
