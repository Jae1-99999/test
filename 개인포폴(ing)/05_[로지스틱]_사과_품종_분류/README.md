# 크기·단맛·과즙 등 7가지 특성으로 사과 품질(good/bad)을 분류할 수 있는가

**작성자:** 안재원 &nbsp;&nbsp;|&nbsp;&nbsp; **작성일:** 2026-11-04 

![Python](https://img.shields.io/badge/Python-3.14.4-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-3.0.5-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-2.5.2-013243?logo=numpy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-0.15.0-4051B5) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-F7931E?logo=scikitlearn&logoColor=white)


## 요약 (Executive Summary)

- **데이터:** Apple Quality / https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality
- **규모:** 4,000 관측치 × 9 변수 (식별자 `A_id` 제거 후 8 변수)
- **문제 유형:** 분류 (이진 로지스틱 회귀, `bad = 0` / `good = 1`)

> 사과 4,000개의 품질(`Quality`)을 크기·무게·단맛·아삭함·과즙·숙성도·산도 7개 연속형 변수로 분류했다.
> 클래스가 2,004 : 1,996으로 균형이라 정확도를 그대로 지표로 쓸 수 있었다.
> 기계적 전처리(후진소거 · 이상치 대체 · 정규화)와 **로짓 선형성 위배에 대한 제곱항 처방**을 각각 체크포인트로 나누어 8개 모형을 비교했고,
> **제곱항을 반영한 모형(독립변수 13개)** 을 최종 채택했다.
> 정확도 = 0.792, AUC = 0.868, F1 = 0.795로, 기준선 모형(정확도 0.749, AUC 0.824) 대비 **정확도 +4.3%p, AUC +0.044** 향상됐다.
> 품질을 가장 크게 좌우하는 요인은 **크기(`Size`, βstd = 1.214)**, 이어서 **단맛(`Sweetness`, 1.105)**, **과즙(`Juiciness`, 0.937)** 이었다.
> 특히 `Crunchiness`는 단독 검정(p = 0.985)과 기준선 모형(p = 0.253)에서는 무관해 보였으나, **제곱항을 넣자 세 번째로 강한 예측 변수**가 됐다.

## 핵심 결과

| 항목 | 내용 |
|---|---|
| 최종 모형 | `logit(P(good)) ~ Sweetness + {Size, Weight, Crunchiness, Juiciness, Ripeness, Acidity}의 1차항 + 제곱항` (`4_가정반영`) |
| 분류 성능 | 정확도 = 0.792, 정밀도 = 0.785, 재현율 = 0.804, F1 = 0.795, AUC = 0.868, Pseudo R² ≈ 0.34 |
| 유의 변수 | 13개 중 12개 유의 (p < .005) — 유일한 비유의 항은 `Crunchiness` 1차항(p = 0.787, 제곱항 짝이라 계층 원칙에 따라 유지) |
| 임계값 | 정확도는 0.5에서 최대(0.792), F1은 0.4에서 최대(0.802) — 목적(정밀도 vs 재현율)에 따라 조정 |
| 가정 검토 | 로짓 선형성 (7종 중 5종 위반 → 제곱항 처방 후 해소) / 독립성 (충족, Durbin-Watson = 2.022) / 다중공선성 (충족, 최대 VIF = 1.61) |
| 이번에 연습한 기법 | 이진 로지스틱 회귀, Box-Tidwell 로짓 선형성 검정과 제곱항 처방 루프, 계층 원칙, 억제효과 확인, 오즈비 해석, 혼동행렬·ROC/AUC, 임계값 조정, 체크포인트 비교 |

## 참고자료

### 데이터 출처

- Kaggle 데이터셋: Apple Quality (`nelgiriyewithana/apple-quality`)
- URL: https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality
- 원출처: Nidula Elgiriyewithana (2023), Kaggle 공개 데이터 (수치는 이미 표준화된 형태로 제공됨)
- 라이선스: Kaggle 데이터셋 페이지에서 확인 필요 (README 작성 시점에 미확인)
- 참고한 커널·문서:
  - 노트북 내 분석 헬퍼 라이브러리(`jussam`, `helper/`)의 로지스틱 회귀 진단·보고 함수

## 회고

- **새로 익힌 기법:** 로지스틱 회귀의 **로짓 선형성 검정(Box-Tidwell)** 으로 위배 변수를 찾아 제곱항을 처방하고 재진단하는 **진단 → 처방 → 검증 → 재진단 루프**를 익혔다. 제곱항이 있을 때 1차항이 유의하지 않아도 남기는 **계층 원칙**, 곡선 관계에서 오즈비를 한 줄로 읽지 않고 두 계수의 **곡선 모양으로 해석**하는 방법도 배웠다.
- **막혔던 지점과 해결 방법:**
  - ① T검정에서 차이가 없던 `Weight`·`Acidity`가 다변량 모형에서는 p < 0.001로 살아났다 → 오류를 의심했으나 **억제효과**임을 확인하고, EDA에서 유의하지 않다는 이유만으로 변수를 버리지 않기로 했다.
  - ② 후진소거로 `Crunchiness`를 지우자는 제안이 나왔으나, 제곱항 `Crunchiness_c2`가 z = 10.40으로 강하게 유의했다 → 1차항만 비유의일 뿐이므로 **계층 원칙에 따라 지우지 않고** AIC 차이(1.93)가 미미한 `4_가정반영`을 최종 모형으로 택했다.
  - ③ 로그 변환으로 선형성을 고치려 했으나 7개 변수가 모두 음수를 포함해 후보에서 빠졌다 → 표준화된 데이터의 특성임을 확인하고 제곱항만으로 처방했다.
- **다음 데이터셋에서 보완할 점:** 성능을 학습 데이터에서 그대로 측정해 **정확도 0.792와 AUC 0.868은 낙관적인 값**이다. 처음부터 학습/검증 분할(또는 교차검증)을 설계하고, 제곱항 대신 구간화·스플라인과 비교하며, 트리 기반 모형과 성능을 견주어 보고 싶다.
