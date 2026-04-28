# 30-Day User Revenue Prediction

**Task:** Data Science Take-Home 3.0 | **Target:** `revenue_30d` | **Signal window:** D1–D3 behavioral features

---

## Project Structure

```
revenue_prediction.ipynb   ← main notebook (EDA + modeling + evaluation + write-up)
train.csv                  ← training data
test.csv                   ← test data
```

---

## Approach

### Architecture: Two-Stage LightGBM

The target `revenue_30d` is **zero-inflated** (~98.3% zeros) with discrete positive values (subscription tiers ~$52.99, $78.99, $145.98). A single regressor struggles with this structure, so a two-stage model is used:

```
Input (D1–D3 features)
       │
       ▼
Stage 1: LGBMClassifier  ──► P(payer)
       │
       ▼
Stage 2: LGBMRegressor   ──► log(1 + revenue) → expm1 → revenue
       │
       ▼
Soft blend: E[revenue] = P(payer) × E[revenue | payer]
```

**Baseline:** Ridge Regression on log-transformed target (direct single-stage).

---

## Notebook Overview

| Section | Content |
|---|---|
| 0. Setup | Library imports and global config |
| 1. Load Data | Load `train.csv` / `test.csv` |
| 2. EDA | Target distribution, missing values, feature correlations, payer vs non-payer distributions |
| 3. Feature Engineering | Median imputation, label encoding, drop leakage/null columns |
| 4. Modeling | Stage 1 classifier + Stage 2 regressor + Ridge baseline |
| 5. Evaluation | MAE, RMSE, MAPE, ROC/PR curves, feature importance |
| 6. Write-Up | Approach rationale, key features, production deployment plan |

---

## Key Results

| Model | MAE | RMSE | MAPE (payers) |
|---|---|---|---|
| Two-stage HARD (thr=0.5) | lowest | — | — |
| Two-stage SOFT (blending) | — | lowest | — |
| Ridge Baseline | highest | highest | highest |

- **Stage 1 AUC-ROC:** 0.9291
- **Stage 1 Avg Precision:** strong separation of payers from non-payers

> Soft blending achieves lower RMSE (better on high-value users); hard threshold achieves lower MAE. Choice depends on business objective.

---

## Most Important Features

| Rank | Feature | Interpretation |
|---|---|---|
| 1 | `first_paid_tap_hour` | Time of day of first paid feature tap — reveals intent timing |
| 2 | `engagement_score` | Composite engagement depth signal |
| 3 | `reg_to_first_action_min` | Speed to first action — faster = more motivated |
| 4 | `converted_in_3d` | Already converted in D1–D3 (strong leakage-free signal) |
| 5 | `paid_to_free_ratio` | Paid vs free feature interaction ratio |
| 6 | `time_to_first_save_hrs` | Activation timing |
| 7 | `monetization_score` | Pre-computed monetization intent composite |
| 8 | `promo_dismiss_rate` | Paywall dismissal pattern |

**Key insight:** *When* a user acts (timing signals) is as predictive as *how much* they act.

---

## Dependencies

```bash
pip install pandas numpy matplotlib seaborn lightgbm scikit-learn
```

---

## Output Files

Running all cells produces the following plots:

| File | Content |
|---|---|
| `target_distribution.png` | Payer rate + revenue histograms |
| `missing_values.png` | Null rate by column |
| `feature_correlations.png` | Top 15 features correlated with payer status |
| `feature_distributions.png` | Key feature distributions by payer vs non-payer |
| `roc_pr_curves.png` | ROC and Precision-Recall curves (Stage 1) |
| `evaluation_plots.png` | Predicted vs actual + calibration by probability decile |
| `feature_importance.png` | Top 15 features for classifier and regressor |

---

## Production Deployment Plan

```
[D1–D3 event stream] → [Feature aggregation job] → [Feature store]
                                                          │
                                     ┌────────────────────┘
                                     ▼
                            [Stage 1: Classifier]  →  P(payer)
                                     │
                                     ▼
                            [Stage 2: Regressor]  →  E[revenue | payer]
                                     │
                          P(payer) × E[revenue | payer] = Predicted LTV
                                     │
                          ┌──────────┴──────────┐
                          ▼                     ▼
                [Marketing bidding]   [Onboarding personalisation]
```

- **Serving:** FastAPI REST endpoint, models serialised via `joblib`. P99 latency < 5ms per user.
- **Retraining:** Weekly on a rolling 90-day window; monitor feature drift with PSI.
- **Monitoring:** Track predicted vs actual payer rate and mean revenue daily; alert on >10% relative drift.
- **Rollout:** Deploy to 5% of traffic first, measure D30 actual revenue impact.

---

## What Would Be Done With More Time

- **Calibration:** Apply Platt scaling or isotonic regression to improve soft blending accuracy
- **Revenue tier classification:** Multi-class sub-model for discrete subscription tiers ($52.99 / $78.99 / $145.98)
- **Cross-validation:** Stratified K-fold for more robust hyperparameter tuning
- **Ensemble:** Blend LightGBM with CatBoost and a neural network for marginal gains
- **Feature selection:** Remove redundant composite scores to reduce overfitting risk
