# Personal Portfolio · Song Tae-ho

> AI Engineering · Data Science · 검색 시스템 · 금융 데이터

**Notion 케이스 스터디** → [Portfolio Hub](https://app.notion.com/p/3df76d2e4c1c80b1b168db16c30a457d)  
**라이브 사이트** → [sth00619.github.io/Personal-Portfolio](https://sth00619.github.io/Personal-Portfolio/)

---

## 원칙

이 레포의 모든 프로젝트는 세 가지를 갖춰야 완료로 인정합니다.

1. **Eval** — 정량 지표 (Recall@10, false-hit rate, Gini, ECE, OPE 추정 오차 등)
2. **Number** — 실제 측정한 숫자
3. **Tradeoff** — 왜 이 설정을 골랐는지, 다음에 무엇을 검증할지 말로 설명 가능

---

## 프로젝트의 흐름

각 프로젝트는 따로 끝나지 않고, 앞 프로젝트의 한계에서 다음 가설이 출발합니다.

### 검색과 생성 품질

- **WO-01 → WO-02**: 검색 평가 하네스에서 출발해 생성 품질을 검색 품질과 분리해 평가합니다.
- **WO-02 → WO-03**: 하이브리드 RAG에서 발견한 컨텍스트 선택 문제가 시맨틱 캐시의 정책 설계로 이어집니다.
- **WO-17**: WO-01과 WO-02의 하이브리드 검색을 상품 검색 랭킹으로 확장합니다. 이진·등급 관련도 두 기준에서 개선 방향은 같지만 크기는 다릅니다. 라벨 문서의 후보 상한과 다른 실제 데이터는 자르지 않고 보존했습니다.

### 광고와 추천

- **WO-07 → WO-08**: 확률 캘리브레이션(calibration)이 입찰 전략 평가로 이어집니다.
- **WO-08 → WO-09**: 관측 지원 범위 문제가 반사실 평가(OPE, Off-Policy Evaluation) 설계로 이어집니다.

### 인과추론, 최적화, 예측

- **WO-10**: 업리프트(uplift) 모델이 기준선을 이기지 못한, 예상과 다른 결과를 보고합니다.
- **WO-11**: 공개 벤치마크로 구현을 먼저 검증한 뒤 시뮬레이션으로 확장합니다.
- **WO-12**: 분위수 예측 구간이 선언한 신뢰수준을 지키는지 분자·분모까지 재현합니다. 집계 레벨에서는 가설과 반대되는 결과가 나왔습니다.

### 금융 리스크와 데이터 분석

- **WO-13**: 무작위 분할이 만드는 과대평가를 시간 분할로 드러냅니다. 결측 피처 제거와 임계값 선택은 검증 구간 안에서만 결정합니다.
- **WO-14**: WO-06의 신용평가를 다중 테이블 조인으로 확장합니다. 판별력 이득과 입력 안정성(PSI)을 같은 비교에서 측정하고, 가설과 다른 결측 피처 결과는 구성 효과까지 밝힙니다.
- **WO-15**: 고객 식별자를 잘못 고르면 재구매율이 0%로 집계되는 함정을 수치로 보여 줍니다. 낮은 재구매율과 희소한 달의 허위 급락은 원인까지 분해합니다.
- **WO-23**: 실제 분기 정정 공시를 접수번호별 XBRL 원본까지 추적해, 시점 기준 조회가 정정 전·후 원본과 일치하는지 확인합니다. 덮어쓰기 방식이 잃는 과거 값의 수도 측정합니다.
- **WO-24**: 같은 모멘텀 전략을 현재 상장 표본과 상장폐지 종목 표본에 적용해 생존 편향의 크기를 측정합니다. 일일 재조정 회계 오류와 동률 비결정성을 수정한 뒤의 수치만 최종 결과로 씁니다.

### LLM 평가와 운영

- **WO-16**: 모델이 생성한 SQL과 벤치마크 정답 SQL을 함께 검토합니다. 가드레일의 안전성과 실행 정확도를 따로 측정하고, 실패 사례 일부를 수동으로 재검토해 모델 오류와 정답 데이터의 경계 사례를 구분합니다.
- **WO-18**: LLM 게이트웨이의 장애조치·속도 제한·비용 집계를 실측합니다. 정상 응답에서 일치하던 비용 장부가 타임아웃 상황에서는 상당량 누락됩니다.
- **WO-19**: WO-07의 평가 자산을 재사용합니다. 전체 정확도를 고정한 채 한 세그먼트만 악화시켜, 평균 지표가 숨기는 회귀를 찾습니다. 통계적 거짓 양성률과 운영 거짓 양성률을 구분해 표본 크기별 탐지력을 보고합니다.
- **WO-20**: SQuAD 2.0 dev셋 전체에서 두 프롬프트를 쌍체 비교합니다. 채점기 버그를 수정하자 효과 크기가 +35.60%p에서 +20.96%p로 바뀌었습니다.
- **WO-21**: 같은 OCR 텍스트에 레이아웃 좌표를 더했을 때 엔터티 연결 성능이 오르는지, 정답 엔터티를 전제로 측정합니다. 공식 평가 문서 50개 중 답변 후보가 있는 47개가 실제 평가 대상입니다.
- **WO-22**: WO-18의 게이트웨이를 비용 정책으로 확장합니다. WO-20의 저장된 응답을 재사용해 난이도 라우팅과 의미 캐시의 비용 절감을 품질 손실과 함께 측정합니다. 캐시 정밀도는 학습 데이터에서 기준을 통과했지만 홀드아웃에서는 미달했습니다.
- **WO-25**: 같은 베이스 모델에서 제로샷·퓨샷·RAG·LoRA를 GSM8K 공식 test 전체로 비교합니다. validation에서 고른 LoRA 설정은 공식 test에서 제로샷보다 낮았고, MMLU 100문항 표본에서는 -2.00%p 변화가 관측됐습니다.

---

## WO 시리즈 — AI Engineering

| # | 프로젝트 | 핵심 결과 | 상태 |
|---|---|---|---|
| [WO-01](./projects/wo-01-retrieval-eval/) | 검색 평가 하네스 | Recall@10 **0.8244** · CI gate | ✅ |
| [WO-02](./projects/wo-02-hybrid-rag/) | 하이브리드 RAG | Hybrid RRF · Faithfulness 0.5667 | ✅ |
| [WO-03](./projects/wo-03-semantic-cache/) | 시맨틱 캐시 | False-hit 0/9 · 비용 67.5%↓(모델링) | ✅ |
| [WO-04](./projects/wo-04-multi-agent/) | 멀티워커 오케스트레이션 | 종료상태 30/30 일치 · 승인 전 지급 0건 | ✅ |
| [WO-05](./projects/wo-05-injection-guard/) | 프롬프트 인젝션 가드레일 | 공격 성공 60→0 · 오탐 2/100 | ✅ |
| [WO-06](./projects/wo-06-credit-scorecard/) | 신용평가 스코어카드 | Gini 0.3045/0.3055 · 재학습신호 0건 | ✅ |
| [WO-07](./projects/wo-07-ctr-calibration/) | 광고 CTR 캘리브레이션 | Criteo ECE 0.0094→0.0025, Avazu로 독립 검증 | ✅ |
| [WO-08](./projects/wo-08-rtb-bidding/) | RTB 입찰 전략 & 예산 페이싱 | 4개 전략 재생 · 관측 지원 범위 내 비교 | ✅ |
| [WO-09](./projects/wo-09-ope-recommender/) | 2단 추천 + 반사실 평가 | DR 실측 대비 오차 0.027%p | ✅ |
| [WO-10](./projects/wo-10-uplift-targeting/) | 프로모션 업리프트 타기팅 | Qini 6개 정책 비교, 반응 기준선이 우위(차이 95% 구간에 0 포함) | ✅ |
| [WO-11](./projects/wo-11-dispatch-vrptw/) | 배달 배차 OR 시뮬레이터 | Solomon gap 0.00\~9.02% · MIP 배치 거리 7.92%↓ | ✅ |
| [WO-12](./projects/wo-12-demand-quantile-forecast/) | 수요 분위수 예측 | 누수 없는 28일 직접 예측, 품목 커버리지 86.82% vs 집계 58.33% | ✅ |
| [WO-13](./projects/wo-13-fraud-detection/) | 실시간 사기탐지 | 시간 분할 PR-AUC 0.5615, 무작위 분할 대비 -22.92%p · 비용 가정 기준 26.07% 절감 | ✅ |
| [WO-14](./projects/wo-14-credit-stability/) | 신용평가 모델 안정성 | 다중 테이블 조인 ROC-AUC +1.801%p · 평균 PSI +0.000085(모든 피처 0.25 미만) | ✅ |
| [WO-15](./projects/wo-15-cohort-retention/) | 코호트·리텐션 분석 | 고객 식별자 오류 시 재구매율 0%, 올바른 식별자로 3.00\~3.12% · 다음 달 가중 리텐션 0.483% | ✅ |
| [WO-16](./projects/wo-16-text-to-sql-guardrails/) | Text-to-SQL 에이전트와 가드레일 | 200문항 표본 EX 28.57%→32.14%(개선 프롬프트+가드레일), 위험 SQL 차단 1/1·공격 10/10, 오탐 0/3 | ✅ |
| [WO-17](./projects/wo-17-hybrid-search-ltr/) | 하이브리드 상품 검색과 LTR | 8,956개 쿼리, 이진 NDCG@10 +0.0155·등급 NDCG@10 +0.0109(두 기준 모두 개선, 크기는 다름) | ✅ |
| [WO-18](./projects/wo-18-llm-gateway/) | LLM 게이트웨이 | 장애 6/6건 backup 전환(손실 0, 최초 전환 80ms), 타임아웃 시 비용 장부 일치율 33.33%(142/426 micro-USD) | ✅ |
| [WO-19](./projects/wo-19-model-regression-detection/) | 모델 회귀 탐지 | 전체 정확도 고정(83.9025%) 속 세그먼트 회귀 -10.0039%p 탐지, 통계·운영 거짓 양성률 구분(1,000행 표본 운영 0/2,000) | ✅ |
| [WO-20](./projects/wo-20-prompt-ab-platform/) | 프롬프트 A/B 테스트 플랫폼 | SQuAD 2.0 전체 11,873문항, 프롬프트 B가 F1 +20.96%p(채점기 수정 전 +35.60%p) · 답변가능 false abstention 0.54%→3.34% | ✅ |
| [WO-21](./projects/wo-21-multimodal-document/) | 멀티모달 문서 key-value 추출 | FUNSD 공식 149/50 분할, 레이아웃 추가 시 entity-link F1 12.01%→62.50%(+50.49%p), 좌표 규칙 기준선 36.36% | ✅ |
| [WO-22](./projects/wo-22-llm-cost-autopilot/) | LLM 비용 오토파일럿 | 라우팅 cutoff 0.50: 비용 -51.04%·F1 -12.22%p · 캐시 추가 절감 49.86%이나 held-out precision 90.49%로 99.5% 기준 미달, F1 -4.46%p | ✅ |
| [WO-23](./projects/wo-23-disclosure-lakehouse/) | 공시 레이크하우스 | 실제 분기 정정 사례, PIT 조회가 정정 전·후 XBRL과 544/544·542/542 완전 일치, 덮어쓰기 대조군은 과거 값 8건 재현 실패 | ✅ |
| [WO-24](./projects/wo-24-portfolio-backtest/) | 한국 주식 백테스트의 생존 편향 점검 | 월간·10bp: 현재 표본 누적 64.9%(CAGR 10.8%, Sharpe 0.488) vs 상폐 포함 표본 -8.5%(CAGR -1.8%, Sharpe 0.093), 누적 수익률 차이 -73.4%p | ✅ |
| [WO-25](./projects/wo-25-finetune-vs-rag/) | 파인튜닝·RAG·프롬프팅 비교 | GSM8K 공식 test 1,319문항, few-shot 733(55.57%) > RAG 716(54.28%) > zero-shot 702(53.22%) > LoRA 620(47.01%), MMLU 100문항 -2.00%p | ✅ |

각 폴더 안의 `README.md`에 문제 정의·가설·시도 순서·결과·측정 경계·AI 활용 구분이 정리되어 있습니다.

---

## 실무 프레임워크 적응·검증 사례

| 프로젝트 | 검증 결과 | 초점 |
|---|---|---|
| [Sonamu 예제 환경 진단](./projects/sonamu-onboarding/) | 개발 DB 테이블 **21개** · 관리자 화면·Sonamu UI·API **3경로 HTTP 200** | 에이전트의 오류 가설을 실제 접속 대상과 실행 결과로 판정 |

공식 Miomock 예제의 로컬 실행을 바탕으로 호스트 PostgreSQL 포트 충돌을 진단하고, 예제 DB만 재매핑해 검증했다. 업스트림 구현과 별도로 작성한 것은 [포트 오버라이드](./projects/sonamu-onboarding/compose.port-override.yml), [점검 스크립트](./projects/sonamu-onboarding/scripts/smoke_miomock.py), [판단 기록](./projects/sonamu-onboarding/SESSION_REVIEW.md)이다.

---

## 다음 확장 — WO-26\~28 (데이터셋 검증 완료, 착수 예정)

다음 세 프로젝트는 WO-01\~25에서 다루지 않은 두 방향으로 범위를 넓힙니다.

- **실험설계 방법론**: A/B 테스트의 통계적 함정 (WO-26)
- **제조 도메인**: 설비 예지보전과 생산 스케줄링. 산업공학 전공과 직결됩니다. (WO-27, WO-28)

세 프로젝트 모두 데이터셋의 출처·라이선스·스키마를 미리 검증해 뒀습니다.

| # | 프로젝트 | 핵심 질문 | 데이터셋 | 상태 |
|---|---|---|---|---|
| WO-26 | A/B 테스트 검정력·순차검정 프레임워크 | 사전 표본 크기 계산 없이 들여다보며 멈추면 거짓 양성률이 실제로 얼마나 높아지는가 | Marketing A/B Testing (Kaggle, CC0, 588,101행 실제 광고 로그) | ⬜ 데이터셋 검증 완료 |
| WO-27 | 제조 설비 예지보전 (RUL 예측) | 센서 시계열로 설비 잔존수명을 얼마나 정확히, 얼마나 일찍 예측할 수 있는가 | NASA C-MAPSS 터보팬 엔진 열화 시뮬레이션 (NASA PCoE 공식 공개) | ⬜ 데이터셋 검증 완료 |
| WO-28 | 제조 생산 스케줄링 최적화 | Job-shop 스케줄링에서 OR 솔버가 공개 벤치마크의 알려진 최적해를 얼마나 재현하는가 | OR-Library job-shop 벤치마크 (ft06/la01\~40, 공식 최적해 포함) | ⬜ 데이터셋 검증 완료 |

각 프로젝트는 착수 시 WO-01\~25와 동일한 구조(문제 정의 → 가설 → 접근 — 시도 순서 → Ship Gate → 측정 경계 → 용어집)로 작성됩니다.

---

## Data Profolio — 데이터 분석·엔지니어링

| # | 프로젝트 | 스택 | 상태 |
|---|---|---|---|
| P1 | 실시간 금융 거래 이상탐지 | XGBoost · Airflow · FastAPI · Redis | ⬜ |
| P2 | SaaS 고객 이탈 예측·코호트 | LightGBM · SHAP · dbt | ⬜ |
| P3 | 서울 대중교통 지연 예측 | PostGIS · LSTM · Mapbox | ⬜ |
| P4 | K-뷰티 글로벌 트렌드 | pytrends · Prophet · ES | ⬜ |
| P5 | 서울 상권 입지 추천 | H3 · PostGIS · Deck.gl | ⬜ |
| P6 | 글로벌 인텔리전스 플랫폼 | Mapbox Globe · Deck.gl | ⬜ |
| P7M | 그로스 마케팅 성과 분석 | GA4 · RFM · ROAS | ⬜ |
| P7P | SaaS 프로덕트 분석 | Aha Moment · RICE · dbt | ⬜ |

---

## 폴더 구조

```
Personal-Portfolio/
├── AGENTS.md              # Codex가 읽는 진입 파일 (CLAUDE.md로 연결)
├── CLAUDE.md              # 공통 규칙 + 문서화 지침
├── README.md              # 이 파일
├── projects/
│   ├── wo-01-retrieval-eval/   # ✅ 검색 평가 하네스
│   ├── wo-02-hybrid-rag/       # ✅ 하이브리드 RAG
│   ├── wo-03-semantic-cache/   # ✅ 시맨틱 캐시
│   ├── wo-04-multi-agent/      # ✅ 멀티워커 오케스트레이션
│   ├── wo-05-injection-guard/  # ✅ 프롬프트 인젝션 가드레일
│   ├── wo-06-credit-scorecard/ # ✅ 신용평가 스코어카드
│   ├── wo-07-ctr-calibration/  # ✅ 광고 CTR 캘리브레이션
│   ├── wo-08-rtb-bidding/      # ✅ RTB 입찰 전략 & 예산 페이싱
│   ├── wo-09-ope-recommender/  # ✅ 2단 추천 + 반사실 평가
│   ├── wo-10-uplift-targeting/ # ✅ 프로모션 업리프트 타기팅
│   ├── wo-11-dispatch-vrptw/   # ✅ 배달 배차 OR 시뮬레이터
│   ├── wo-12-demand-quantile-forecast/ # ✅ 수요 분위수 예측
│   ├── wo-13-fraud-detection/  # ✅ 실시간 사기탐지
│   ├── wo-14-credit-stability/ # ✅ 신용평가 모델 안정성
│   ├── wo-15-cohort-retention/ # ✅ 코호트·리텐션 분석
│   ├── wo-16-text-to-sql-guardrails/ # ✅ Text-to-SQL 에이전트와 가드레일
│   ├── wo-17-hybrid-search-ltr/ # ✅ 하이브리드 상품 검색과 LTR
│   ├── wo-18-llm-gateway/      # ✅ LLM 게이트웨이
│   ├── wo-19-model-regression-detection/ # ✅ 모델 회귀 탐지
│   ├── wo-20-prompt-ab-platform/ # ✅ 프롬프트 A/B 테스트 플랫폼
│   ├── wo-21-multimodal-document/ # ✅ 멀티모달 문서 key-value 추출
│   ├── wo-22-llm-cost-autopilot/ # ✅ LLM 비용 오토파일럿
│   ├── wo-23-disclosure-lakehouse/ # ✅ 공시 레이크하우스
│   ├── wo-24-portfolio-backtest/ # ✅ 한국 주식 백테스트의 생존 편향 점검
│   ├── wo-25-finetune-vs-rag/  # ✅ 파인튜닝·RAG·프롬프팅 비교
│   ├── sonamu-onboarding/      # ✅ Sonamu 예제 환경 진단
│   ├── wo-26-ab-testing-framework/  # ⬜ A/B 테스트 프레임워크 (예정)
│   ├── wo-27-predictive-maintenance/  # ⬜ 설비 예지보전 (예정)
│   ├── wo-28-job-shop-scheduling/  # ⬜ 생산 스케줄링 (예정)
│   └── ...
└── track-d-sql/           # SQL·DB 학습 기록 (예정)
```

---

## AI 활용 방식

모든 프로젝트 README에 **AI 활용 구분** 섹션이 있습니다.

| 직접 작성 | Codex 활용 |
|---|---|
| 목표·제약·Ship Gate·기술 선택·시행착오 판단·결과 해석 | 보일러플레이트·Docker·스캐폴딩·반복 계산·테스트 코드 |

코드가 왜 그렇게 작동하는지 설명할 수 없는 부분은 사용하지 않았습니다.
