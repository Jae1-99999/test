# 크기와 품질 등급으로 다이아몬드 가격을 설명할 수 있는가

**작성자:** 안재원 &nbsp;&nbsp;|&nbsp;&nbsp; **작성일:** 2026-07-28 

![Python](https://img.shields.io/badge/Python-3.13.9-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-3.0.3-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-2.4.2-013243?logo=numpy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-0.14.6-4051B5) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-F7931E?logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-4.7.0-9ACD32) ![SHAP](https://img.shields.io/badge/SHAP-0.52.0-FF0D57)


## 요약 (Executive Summary)

- **데이터:** Diamonds Dataset / https://www.kaggle.com/datasets/shivam2503/diamonds
- **규모:** 53,940 관측치 × 10 변수 (품질 점검 후 53,772 관측치)
- **문제 유형:** 예측(회귀)

> 라운드 컷 다이아몬드 53,772개의 가격(`price`, USD)을 크기(`carat`·`x`·`y`·`z`), 비율(`depth`·`table`), 품질 등급(`cut`·`color`·`clarity`)으로 설명했다.
> 기계적 전처리(로그 변환 · 이상치 대체 · VIF · 후진소거)와 도메인 지식 기반 변수 제거를 각각 체크포인트로 나누어 6개 모형을 비교했고,
> **`log(price) ~ log(carat) + 등급 더미 17개` 모형**을 최종 채택했다.
> 조정 R² = 0.983(원본 척도 R² = 0.960), RMSE = $796로, 기준선 모형(RMSE $1,155) 대비 **오차를 31.1% 낮췄다.**
> 가격을 가장 크게 좌우하는 요인은 **중량(`carat`, β = +1.085)** 이며, 중량이 1% 늘면 가격은 1.88% 오른다.
> 등급은 크기를 통제해야 효과가 드러났다. 같은 중량이면 투명도 IF는 I1보다 **+204%**, 색상 D는 J보다 **+67%**, 컷 Ideal은 Fair보다 **+18%** 비싸다.
> 추가로 랜덤포레스트·LightGBM과 비교한 결과, 머신러닝이 예측 오차를 약 36% 더 줄였지만 **중요 변수 순서(크기 > 투명도 > 색상 > 컷)는 선형회귀와 같았다.**

## 핵심 결과

| 항목 | 내용 |
|---|---|
| 최종 모형 | `log(price) ~ log(carat) + cut + color + clarity` (등급은 더미 17개, 기준 Fair·J·I1) |
| 설명력 | 조정 R² = 0.983 (원본 척도 R² = 0.960) &nbsp;/&nbsp; RMSE = $796, MAE = $403 |
| 유의 변수 | 18개 전부 유의 (HC3 기준 p < .001) — 세 등급 모두 등급이 오를수록 계수가 단조 증가 |
| 변수 그룹별 설명력 | 크기만 R² = 0.933 / 등급만 R² = 0.084 / 크기 + 등급 R² = 0.983 |
| 가정 검토 | 선형성 (위반·대표본 민감) / 정규성 (위반·꼬리 이탈) / 등분산성 (위반·HC3 보정) / 독립성 (DW 1.252, 행 정렬 탓 — 무작위 순서에서 2.002) |
| 머신러닝 비교 (검증 RMSE) | 선형회귀 $818 / 랜덤포레스트 $522 / LightGBM $522 (−36%) — SHAP 그룹 비중 크기 73.5% > 투명도 13.8% > 색상 9.4% > 컷 1.8% |
| 이번에 연습한 기법 | 로그 변환 자동 판정, 서열형 등급의 더미 변환, IQR 이상치 대체, VIF 기반 공선성 제거, 후진소거법, 4대 가정 검정, HC3 로버스트 표준오차, 트리 모델 비교와 SHAP |

## 참고자료

### 데이터 출처

- Kaggle 데이터셋: Diamonds (`shivam2503/diamonds`)
- URL: https://www.kaggle.com/datasets/shivam2503/diamonds
- 원출처: R `ggplot2` 패키지 내장 데이터셋 `diamonds` (Wickham, H. *ggplot2: Elegant Graphics for Data Analysis*, Springer)
- 라이선스: Kaggle 페이지 표기를 따른다 (원출처 `ggplot2`는 MIT 라이선스)
- 참고한 문서:
  - GIA 4Cs 등급 체계 (Cut · Color · Clarity · Carat) — 등급 순서 지정 근거

## 회고

- **새로 익힌 기법:** 서열형 등급 변수를 **지정한 순서대로 더미 변환**해 기준 등급(최하 등급) 대비 % 효과로 읽는 방법, 로그-로그 모형의 계수를 **탄력성**으로 해석하는 방법, 그리고 트리 모델의 중요도를 **SHAP 그룹 합계**로 묶어 선형회귀 결론과 대조하는 방법이다.
- **막혔던 지점과 해결 방법:**
  - ① ANOVA에서 세 등급 모두 "좋은 등급일수록 싸다"로 나와 가설과 정반대였다 → 등급별 평균 `carat`을 비교해 **좋은 등급일수록 작은 다이아몬드가 많다는 교란**을 확인했고, `carat`을 통제한 다변량 모형에서 방향이 바로잡혔다.
  - ② 로그 모형의 RMSE가 0.134로 나와 기준선($1,155)과 비교가 되지 않았다 → helper가 로그 예측값을 원래 단위로 되돌리지 않던 문제를 찾아 수정했고, 모든 모형을 **USD 기준 RMSE**로 비교했다.
  - ③ 독립성 검정(DW = 1.252)이 위반으로 나왔다 → 횡단면 데이터인데도 걸린 이유를 추적해 **원본 행이 가격순으로 정렬**되어 있음을 확인했고, 행을 섞은 잔차에서는 DW = 2.002로 문제가 없었다.
- **다음 데이터셋에서 보완할 점:** 머신러닝이 선형회귀보다 오차를 36% 더 줄인 것은 **크기 × 등급 교호작용**이 실제로 있다는 신호다. 다음에는 교호작용 항과 가격 상한($18,823) 부근의 절단 효과를 모형에 반영하고, 처음부터 학습/검증 분할을 설계해 선형 모형의 성능도 일반화 기준으로 보고하고 싶다.
