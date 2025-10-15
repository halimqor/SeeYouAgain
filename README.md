```markdown
# H&M 패션 추천 시스템: 리텐션 기반 개인화 추천

## 프로젝트 개요

H&M 고객 데이터를 활용하여 **리텐션을 높이는 상품 추천 시스템**을 구축하는 프로젝트입니다.
단순히 고객이 구매할 만한 상품을 예측하는 것을 넘어, **고객을 다시 돌아오게 만드는** 추천 전략을 개발합니다.

### 핵심 차별점
- 코호트 분석을 통한 리텐션 패턴 파악
- 세그먼트별 리텐션 특성 분석
- 리텐션 향상을 목표로 한 추천 모델 설계
- 콜드 스타트 문제 해결 전략 포함

## 비즈니스 목표

1. **고객 리텐션 향상**: 재구매율을 높여 고객 생애 가치(LTV) 증대
2. **세그먼트별 맞춤 전략**: 고객 그룹별 최적화된 추천
3. **이탈 방지**: 리텐션 낮은 케이스 파악 및 개선
4. **다양성 확보**: 단일 카테고리 편중 방지로 장기 관계 구축

## 데이터셋

### 제공 데이터
```
📦 H&M Dataset (2018-09-20 ~ 2020-09-22)
├── 📄 transactions_train.csv (3.49 GB)
│   ├── t_dat: 구매 날짜
│   ├── customer_id: 고객 ID (해시)
│   ├── article_id: 제품 ID
│   ├── price: 구매 가격
│   └── sales_channel: 판매 채널
│
├── 📄 articles.csv
│   ├── article_id: 제품 ID
│   ├── product_code, prod_name: 제품 정보
│   ├── product_type_name, product_group_name: 카테고리
│   ├── colour_group_name: 색상
│   ├── department_name, section_name: 부서/섹션
│   └── detail_desc: 제품 상세 설명
│
├── 📄 customers.csv
│   ├── customer_id: 고객 ID
│   ├── Active, FN: 활동 상태
│   ├── club_member_status: 멤버십 상태
│   ├── fashion_news_frequency: 뉴스레터 수신 빈도
│   ├── age: 나이
│   └── postal_code: 우편번호 (해시)
│
├── 📁 images/ (105,542개 제품 이미지)
│   └── 010-048/ (제품 코드별 폴더)
│
└── 📄 sample_submission.csv
    └── customer_id별 추천 상품 12개 형식
```

### 데이터 특성
- **기간**: 2018년 9월 ~ 2020년 9월 (약 2년)
- **패션 트렌드 주기**: 6개월~1년 단기 순환 구조 시기
- **거래 규모**: 대용량 (3.49GB)
- **익명화**: 고객 ID, 우편번호 해시 처리

## 프로젝트 구조

```
📂 h&m-recommendation-project/
├── 📁 data/                    # 데이터 (클라우드 연동)
│   ├── raw/                    # 원본 데이터
│   └── processed/              # 전처리된 데이터
│
├── 📁 notebooks/               # 분석 노트북
│   ├── 01_EDA.ipynb
│   ├── 02_cohort_analysis.ipynb
│   ├── 03_segmentation.ipynb
│   ├── 04_modeling.ipynb
│   └── 05_simulation.ipynb
│
├── 📁 src/                     # 소스 코드
│   ├── data/                   # 데이터 로딩/전처리
│   ├── features/               # Feature Engineering
│   ├── models/                 # 모델 구현
│   └── utils/                  # 유틸리티 함수
│
├── 📁 outputs/                 # 결과물
│   ├── figures/                # 시각화
│   ├── models/                 # 저장된 모델
│   └── submissions/            # 제출 파일
│
├── 📁 reports/                 # 리포트
│   ├── phase1_cohort.md
│   ├── phase2_segmentation.md
│   ├── phase3_modeling.md
│   └── final_report.md
│
├── 📄 requirements.txt         # 패키지 의존성
├── 📄 README.md               # 본 문서
└── 📄 config.yaml             # 설정 파일
```

## 방법론

### 하이브리드 접근: 리텐션 기반 세그먼트별 추천

```mermaid
graph LR
    A[Phase 1: 코호트 분석] --> B[Phase 2-1: 세그멘테이션]
    B --> C[Phase 2-2: 세그먼트별 리텐션 분석]
    C --> D[Phase 3: 추천 모델 구축]
    D --> E[Phase 4: 시뮬레이션]
```

### Phase 1: 코호트 분석 (1주)
**목표**: 시간에 따른 고객 리텐션 패턴 파악

- 첫 구매월 기준 코호트 생성
- 1/3/6개월 리텐션율 계산
- 계절성 영향 분석 (6개월~1년 순환 고려)
- 평균 재구매 간격 및 이탈 시점 파악

**핵심 질문**:
- 언제 고객이 가장 많이 이탈하는가?
- 계절에 따라 리텐션이 어떻게 변하는가?
- 첫 구매 후 얼마나 빨리 재구매하는가?

### Phase 2-1: 고객 세그멘테이션 (3-4일)
**목표**: 유사한 행동 패턴의 고객 그룹화

**세그먼트 기준**:
- RFM 분석 (Recency, Frequency, Monetary)
- 구매 다양성 (카테고리 수)
- 평균 구매 간격
- 선호 가격대
- 멤버십 상태

**예상 세그먼트**:
- VIP 고객 (고빈도, 고금액)
- 충성 고객 (중빈도, 규칙적)
- 신규 고객 (최근 가입)
- 할인 헌터 (저가 선호)
- 이탈 위험 고객 (장기 미구매)

### Phase 2-2: 세그먼트별 리텐션 분석 (3-4일)
**목표**: 어떤 세그먼트가 왜 리텐션이 높은지 파악

**분석 항목**:
- 세그먼트별 평균 리텐션율 비교
- 고리텐션 세그먼트의 구매 패턴
  - 선호 카테고리 (베이직 vs 트렌드)
  - 색상 선호도
  - 가격대 분포
  - 구매 다양성
- 세그먼트 간 전환 패턴 분석

**리텐션 낮아지는 케이스 파악**:
- 첫 구매가 할인 상품인 경우
- 단일 카테고리만 구매
- 고가 상품만 구매
- 계절 상품만 구매
- 구매 간격이 불규칙한 경우

### Phase 3: 추천 모델 구축 (2주)
**목표**: 리텐션을 높이는 상품 추천

**모델 전략**:

1. **Feature Engineering**
   - 세그먼트 레이블
   - RFM 스코어
   - 구매 패턴 통계
   - 시계열 특성
   - 제품 속성

2. **추천 알고리즘**
   - Collaborative Filtering (협업 필터링)
   - Content-Based Filtering (콘텐츠 기반)
   - Matrix Factorization (행렬 분해)
   - XGBoost/LightGBM
   - 앙상블

3. **목표 함수**
   - 단순 구매 확률이 아닌 **리텐션 향상 확률** 최적화
   - 세그먼트 전환 유도 가중치

4. **콜드 스타트 해결**
   - 신규 고객: 나이/지역 기반 인기 상품
   - 구매 1-2회: 하이브리드 (개인화 50% + 인기도 50%)
   - 구매 3회 이상: 완전 개인화

5. **다양성 확보**
   ```
   추천 12개 구성:
   - 주력 카테고리: 5개
   - 유사 카테고리: 4개
   - 새로운 카테고리: 2개 (탐색 유도)
   - 트렌드 상품: 1개
   
   규칙:
   - 같은 product_code 최대 2개
   - 색상 최소 3가지 이상
   - 가격대 분산 (저/중/고)
   ```

**검증 방법**:
- 시간 기반 분할: 마지막 6개월을 테스트셋으로
- 평가 지표: MAP@12, Precision@12, Recall@12
- 세그먼트별 성능 평가

### Phase 4: 시뮬레이션 및 분석 (1주)
**목표**: 실제 비즈니스 임팩트 추정

**시뮬레이션 시나리오**:
- Case 1: 인기 상품 추천 (베이스라인)
- Case 2: 리텐션 높은 세그먼트 스타일 추천
- Case 3: 하이브리드 (인기 + 리텐션)

**측정 지표**:
- 추천 정확도 (MAP@12)
- 예상 리텐션 향상률
- 세그먼트 전환율
- 예상 매출 증가분

## 기술 스택

### 개발 환경
- **플랫폼**: Google Colab (GPU)
- **데이터 저장**: Google Drive / Google Cloud Storage
- **버전 관리**: Git/GitHub

### 주요 라이브러리
```python
# 데이터 처리
pandas >= 1.5.0
numpy >= 1.23.0
dask >= 2023.1.0  # 대용량 데이터 처리

# 시각화
matplotlib >= 3.6.0
seaborn >= 0.12.0
plotly >= 5.11.0

# 머신러닝
scikit-learn >= 1.2.0
xgboost >= 1.7.0
lightgbm >= 3.3.0

# 추천 시스템
implicit >= 0.7.0  # Matrix Factorization
surprise >= 1.1.0  # Collaborative Filtering

# 딥러닝 (선택)
tensorflow >= 2.11.0
pytorch >= 2.0.0

# 유틸리티
tqdm >= 4.64.0
joblib >= 1.2.0
pyyaml >= 6.0
```

## 타임라인

| 주차 | Phase | 주요 작업 | 마일스톤 |
|------|-------|----------|----------|
| 1주차 | Phase 1 | 코호트 분석 | 리텐션 패턴 파악 완료 |
| 2주차 | Phase 2 | 세그멘테이션 + 리텐션 분석 | 세그먼트별 인사이트 도출 |
| 3-4주차 | Phase 3 | 추천 모델 구축 및 검증 | 모델 완성 |
| 5주차 | Phase 4 | 시뮬레이션 및 최종 정리 | 최종 리포트 작성 |

## 예상 결과물

### 분석 결과
1. **코호트 분석 리포트**
   - 월별 코호트 리텐션 매트릭스
   - 이탈 시점 및 원인 분석
   - 계절성 영향 분석

2. **세그먼트 프로파일**
   - 3-5개 고객 세그먼트 정의
   - 세그먼트별 특성 및 구매 패턴
   - 리텐션 비교 분석

3. **리텐션 인사이트**
   - 리텐션 높은/낮은 케이스 발견
   - 세그먼트 전환 경로 분석
   - 액션 가능한 전략 제시

### 모델 결과
1. **추천 모델**
   - 고객별 상품 추천 12개
   - MAP@12 성능 지표
   - 세그먼트별 추천 전략

2. **비즈니스 시뮬레이션**
   - 리텐션 향상 예측
   - ROI 분석
   - A/B 테스트 설계안

### 제출 파일
```
submission.csv
├── customer_id
└── prediction (12개 article_id, 공백 구분)
```

## 주요 인사이트 (예상)

### 리텐션 패턴
- "첫 구매 후 2주 내 재구매 유도가 3개월 리텐션에 결정적"
- "다양한 카테고리 구매 고객의 리텐션이 단일 카테고리 대비 2배"
- "베이직 아이템 구매 고객이 트렌드 아이템 고객보다 리텐션 높음"

### 세그먼트 특성
- "VIP 고객은 신상품 선호, 리텐션 80%"
- "할인 헌터는 세일 기간만 방문, 리텐션 30%"
- "충성 고객은 월 1회 규칙적 구매, 리텐션 65%"

### 추천 전략
- "신규 고객에게 베이직 + 트렌드 조합 추천 시 리텐션 1.5배"
- "단일 카테고리 고객에게 보완 아이템 추천으로 세그먼트 전환"

## 확장 가능성

### 단기
- A/B 테스트를 통한 실제 효과 검증
- 세그먼트별 마케팅 캠페인 설계
- 이탈 위험 고객 타겟팅 프로그램

### 중기
- 실시간 추천 시스템 구축
- 이미지 기반 추천 추가
- 재고 최적화와 연계

### 장기
- 다른 패션 브랜드 적용
- 옴니채널 전략 수립
- 예측 기반 재고 관리

## 참고 자료

### 데이터셋 출처
- Kaggle: H&M Personalized Fashion Recommendations
- https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations

### 관련 논문
- Collaborative Filtering for Implicit Feedback Datasets (Hu et al., 2008)
- Neural Collaborative Filtering (He et al., 2017)
- Session-based Recommendations with Recurrent Neural Networks (Hidasi et al., 2016)

### 패션 트렌드 참고
- 2018-2020 패션 트렌드: 6개월~1년 단기 순환 구조
- 현재(2025): 2주 단위 마이크로 트렌드 시대

## 라이선스

본 프로젝트는 학습 및 포트폴리오 목적으로 작성되었습니다.

## 연락처

프로젝트 관련 문의: [Your Contact]

---

**Last Updated**: 2025-10-15
**Status**: 🚀 Phase 0 - Planning Complete
```
