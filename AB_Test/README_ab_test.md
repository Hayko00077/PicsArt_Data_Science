# A/B Test Analysis: Subscription Paywall Redesign — README

**Data Science Take-Home Task 2**
**Variant A** = Control (existing paywall) | **Variant B** = Treatment (redesigned paywall)
**Significance level:** α = 0.05

---

## Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy
```

---

## Notebook Overview

### Part 1 — Data Exploration & Cleaning

Loads `ab_dataset.csv` and addresses 4 data quality issues before analysis:

| Issue | Rows Affected | Fix |
|---|---|---|
| Duplicate `visit_id`s (logging duplicates) | ~9,045 (~1%) | Drop exact duplicates |
| Non-round revenue values (floating-point noise) | 53 rows | Remove corrupted entries |
| `conversion=1` with `revenue=0` | 1 row | Remove as inconsistent |
| Traffic spike in week 2 (Oct 6–8) | — | Flagged; examined in time-series |

### Part 2 — Statistical Analysis

**Primary metric — Conversion Rate:**
Two-proportion z-test with 95% CI and Cohen's h effect size.

**Secondary metric — Revenue per Visitor:**
Mann-Whitney U test (justified by zero-inflated distribution) + 5,000-iteration bootstrap CI. Revenue tier mix among converters tested separately.

Results summary:

| Metric | A (Control) | B (Treatment) | Lift | p-value | Significant? |
|---|---|---|---|---|---|
| Conversion Rate | 0.475% | 0.494% | +3.96% | 0.202 | ❌ No |
| Revenue per Visitor | $0.2233 | $0.2400 | +7.47% | 0.200 | ❌ No |
| Revenue per Converter | $47.02 | $48.61 | +3.4% | 0.021 | ✅ Yes* |

*B shifts converters toward the $60–75 tier (~+4pp). Real signal, but affects only the ~0.5% who convert.

### Part 3 — Deeper Analysis

**3a. Time-Series Analysis**
Daily CVR plotted per variant alongside daily traffic volume. Key finding: CVR declines in both variants during the paid UA traffic spike — a non-stationarity issue, not a treatment effect. The A/B gap is inconsistent day-to-day, consistent with sampling noise.

**3b. Sample Size & Power Analysis**
Computes the Minimum Detectable Effect (MDE) at 80% power for the actual sample size, the sample required to detect the observed lift, and a sequential p-value table across the experiment timeline.

Key finding: the experiment needed ~2.1M visits per arm; it collected ~443K (~21% of requirement). The test is severely underpowered for the observed effect size.

### Part 4 — Recommendation

**Do not ship Variant B yet. Re-run with adequate sample size.**

Direction is consistently positive (B > A on both metrics, most days), but the confidence intervals are too wide to confirm the effect is real. If the observed lift were genuine, rollout would generate roughly **+$275K/year** at current traffic. Follow-up: 6–8 week re-run targeting 2.1M visits per arm, restricted to organic/high-intent traffic.

---

## Key Numbers

| | Variant A | Variant B |
|---|---|---|
| Visits | ~443K | ~443K |
| Conversions | ~2,100 | ~2,190 |
| CVR | 0.475% | 0.494% |
| Revenue per visitor | $0.2233 | $0.2400 |
| Revenue per converter (median) | $47.02 | $48.61 |

---

## Output Files

| File | Content |
|---|---|
| `cvr_comparison.png` | Conversion rate bar chart with 95% CI error bars |
| `revenue_analysis.png` | Revenue per visitor + revenue tier mix among converters |
| `timeseries.png` | Daily CVR and daily traffic volume by variant |
