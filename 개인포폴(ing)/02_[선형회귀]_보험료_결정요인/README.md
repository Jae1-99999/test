# 흡연 여부와 나이·BMI로 의료보험 청구 비용을 설명할 수 있는가

**작성자:** 안재원 &nbsp;&nbsp;|&nbsp;&nbsp; **작성일:** 2026-10-15 

![Python](https://img.shields.io/badge/Python-3.14.4-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-3.0.5-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-2.5.2-013243?logo=numpy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-0.15.0-4051B5) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-F7931E?logo=scikitlearn&logoColor=white)


## 요약 (Executive Summary)

- **데이터:** Medical Cost Personal Datasets / https://www.kaggle.com/datasets/mirichoi0218/insurance
- **규모:** 1,337 관측치 × 7 변수 (원본 1,338행에서 중복 1건 제거)
- **문제 유형:** 예측(회귀)

> 가입자 1,337명의 의료보험 청구 비용(`charges`)을 나이·성별·BMI·자녀 수·흡연 여부·거주 지역 6개 변수로 설명했다.
> EDA(상관분석 · T검정 · ANOVA)로 `sex`·`region`을 제외한 뒤, 전처리(로그 변환 · 이상치 대체 · VIF · 스케일링)를 하나씩 누적한 5개 체크포인트를 비교했고,
> **전처리를 더하지 않은 기준선 모형(독립변수 4개)** 을 최종 채택했다.
> R² = 0.750(조정 R² = 0.749), RMSE = 6,059달러, MAE = 4,181달러이며, 로그 변환 모형(달러 환산 R² = 0.532, RMSE = 8,281)보다 **오차가 26.8% 낮았다.**
> 청구 비용을 가장 크게 좌우하는 요인은 **흡연 여부(`smoker`, β = 0.794)** 로, 나이·BMI·자녀 수가 같다면 흡연자는 비흡연자보다 약 **23,810달러** 더 높다.
> 즉 청구 비용은 **흡연 여부로 크게 갈리고, 나이와 BMI로 조금씩 달라지는** 구조다.

## 핵심 결과

| 항목 | 내용 |
|---|---|
| 최종 모형 | `charges ~ smoker + age + bmi + children` (기준선, 전처리 미적용) |
| 설명력 | R² = 0.750 (조정 R² = 0.749) &nbsp;/&nbsp; RMSE = 6,059 ($), MAE = 4,181 |
| 유의 변수 | 4개 전부 유의 (HC3 기준 p < .005) — `smoker`·`age`·`bmi`·`children` |
| 영향력 순위 | `smoker` (β = 0.794, B = 23,810) > `age` (0.299, 258) > `bmi` (0.162, 322) > `children` (0.047, 473) |
| 제외 변수 | `sex` (Mann-Whitney U, p = 0.695), `region` (Welch's ANOVA, p = 0.053 · 효과크기 Negligible) |
| 가정 검토 | 선형성 (위반) / 정규성 (위반) / 등분산성 (위반·HC3 보정) / 독립성 (충족, Durbin-Watson = 2.088) |
| 이번에 연습한 기법 | 중복·결측 점검, IQR 이상치 판정, 로그 변환 자동 판정, VIF 기반 공선성 제거, 후진소거법, 비모수 검정(Mann-Whitney U · Welch's ANOVA · Games-Howell), 4대 가정 검정, HC3 로버스트 표준오차 |

## 참고자료

### 데이터 출처

- Kaggle 데이터셋: Medical Cost Personal Datasets (`mirichoi0218/insurance`)
- URL: https://www.kaggle.com/datasets/mirichoi0218/insurance
- 원출처: Lantz, B. (2013). *Machine Learning with R*, Packt Publishing — 미국 인구통계 통계를 바탕으로 만든 실습용 데이터
- 라이선스: Database Contents License (DbCL) v1.0 (Kaggle 표기 기준)
- 참고한 커널·문서:
  - 노트북 내 분석 헬퍼 라이브러리(`jussam`, `helper/`)의 전처리·검정 함수

## 회고

- **새로 익힌 기법:** 정규성·등분산 충족 여부에 따라 **검정 방법이 자동으로 바뀌는 과정**(상관분석은 Spearman, 2집단은 Mann-Whitney U, 4집단은 Welch's ANOVA + Games-Howell)을 익혔다. 또 전처리를 하나씩 누적한 **체크포인트로 각 처리의 기여도를 분리 측정**하고, 등분산 위배 시 **HC3 로버스트 표준오차**로 유의성을 보정했다.
- **막혔던 지점과 해결 방법:**
  - ① 종속변수에 로그를 씌우자 R²가 0.750 → 0.763으로 오른 것처럼 보였지만, 척도가 달라 비교할 수 없었다 → 예측값을 `exp()`로 달러 단위로 되돌려 보니 R²는 **0.532로 오히려 하락**했고, 이에 **원본 척도 RMSE를 주 지표**로 삼아 로그 변환 전의 기준선을 최종 모형으로 택했다.
  - ② `children`이 왜도(0.94)만 보고 `log1p` 대상으로 자동 판정되었다 → 값이 0~5뿐인 **이산 count 변수**라 변환 실익이 없다는 점을 짚고, 기계적 판정을 그대로 따르지 않고 맥락으로 재검토했다.
  - ③ 이상치 대체·공선성 제거·스케일링 단계의 성능표 수치가 거의 또는 완전히 같았다 → 영향 범위가 `bmi` 9건뿐이고 VIF 최대 1.01이라 **변화가 없는 것이 정상**임을 확인했다.
- **다음 데이터셋에서 보완할 점:** 선형성·정규성 위배를 **발견하는 것**에서 그쳤고 해소하지는 못했다. `smoker × bmi` 상호작용항, `age` 2차항, 흡연자·비흡연자 집단별 모형 분리를 시도하고, 처음부터 학습/검증 분할(또는 교차검증)을 설계해 성능 수치를 일반화 가능한 값으로 보고하고 싶다.
