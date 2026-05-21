# MIMIC-III 기반 ICU 원내 사망 예측

2025년 1학기 파이썬을 이용한 데이터 및 신호처리 수업 프로젝트

MIMIC-III 임상 데이터를 활용하여 ICU 입원 환자의 원내 사망을 예측하고,
XGBoost, LSTM, RETAIN 세 모델의 성능과 해석 가능성을 비교

---

## 프로젝트 개요

- **데이터**: MIMIC-III 
- **목표**: 입실 후 48시간 데이터로 원내 사망 예측
- **코호트**: 34,146명 (사망률 9.7%)

---

## 모델 성능

| 모델 | AUROC | AUPRC |
|------|-------|-------|
| XGBoost | 0.9046 | 0.6323 |
| RETAIN | 0.8616 | 0.5738 |
| LSTM | 0.8593 | 0.5755 |

---

## 노트북 구성

| 노트북 | 내용 |
|--------|------|
| 1_data_extraction | 코호트 구성, 바이탈/혈액검사 추출 |
| 2_preprocessing | 이상치 처리, 시간별 집계, 결측치 처리 |
| 3_eda | 코호트 분포, 사망/생존 그룹 비교, 시계열 패턴 |
| 4_modeling | XGBoost (SHAP), LSTM |
| 5_retain | RETAIN, Attention 시각화, 모델 비교 |

---

## 사용 변수

**바이탈 사인 (8개)**
Heart Rate, SBP, DBP, MBP, SpO2, Respiratory Rate, Temperature, Glucose

**혈액검사 (10개)**
Creatinine, BUN, WBC, Hemoglobin, Platelets, Sodium, Potassium, Bicarbonate, Lactate, Bilirubin

---

## 참고 문헌
- [Wang et al. (2020). MIMIC-Extract. ACM CHIL.](https://arxiv.org/abs/1907.08322)
- [Choi et al. (2016). RETAIN. NeurIPS.](https://www.nature.com/articles/s41597-019-0103-9)
