# PicsArt Data Science — Take-Home Projects

Three end-to-end data science projects covering A/B testing, funnel analysis, and revenue prediction for a freemium photo editor platform.

---

## Repository Structure

```
PicsArt_Data_Science/
├── AB_Test/
│   ├── ab_test_analysis.ipynb
│   ├── ab_dataset.csv
│   └── README.md
├── Funnel_Analysis/
│   ├── subscription_funnel_analysis.ipynb
│   └── README.md
└── Revenue_Prediction/
    ├── revenue_prediction.ipynb
    ├── train.csv
    ├── test.csv
    └── README.md
```

---

## Projects Overview

### 1. [AB_Test](./AB_Test/README.md)
Statistical analysis of a subscription paywall redesign experiment (Variant A vs B). Covers data cleaning, two-proportion z-test, Mann-Whitney U for revenue, time-series analysis, power analysis, and a shipping recommendation.

**Key result:** No statistically significant difference detected — test was underpowered (~21% of required sample). Consistent positive direction (B > A) warrants a larger follow-up test.

### 2. [Funnel_Analysis](./Funnel_Analysis/README.md)
End-to-end conversion funnel analysis across 8 stages (App Open → Subscription Done) segmented by platform (iOS/Android) and country (Brazil, Vietnam, Egypt, Germany). Includes bonus statistical significance tests, ROI modelling, Sankey diagram, and cohort retention.

**Key result:** 89% drop-off before registration screen is the single biggest opportunity. Apple registration rate (71.5%) outperforms Android (51.0%) by 20pp — statistically significant.

### 3. [Revenue_Prediction](./Revenue_Prediction/README.md)
Two-stage LightGBM model to predict 30-day user revenue using only the first 3 days of behavioral signals. Stage 1 classifies payers vs non-payers (AUC-ROC 0.9291), Stage 2 regresses log-revenue among predicted payers with soft probability blending.

**Key result:** Timing signals (`first_paid_tap_hour`, `reg_to_first_action_min`) are the strongest predictors of payment intent.

---

## Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy plotly lightgbm scikit-learn
```

---

## Dataset Context

| Project | Period | Markets | Platform |
|---|---|---|---|
| AB_Test | Oct 2023 | — | iOS & Android |
| Funnel_Analysis | Nov 6–19, 2023 | Brazil, Vietnam, Egypt, Germany | iOS & Android |
| Revenue_Prediction | — | — | — |
