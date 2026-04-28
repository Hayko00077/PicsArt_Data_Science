# Subscription Funnel Analysis — README

**Dataset:** November 6–19, 2023 | **Markets:** Brazil, Vietnam, Egypt, Germany | **Platform:** iOS & Android (freemium photo editor)

---

## Project Structure

```
subscription_funnel_analysis.ipynb   ← main notebook (all analysis + bonus sections)
```

### Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy plotly
```

> **Plotly** is used for the Sankey diagram (Part 7). If not installed, the cell automatically falls back to a matplotlib version.

---

## Notebook Overview

### Part 1 — Funnel Analysis
Builds the end-to-end conversion funnel across 8 stages (App Open → Subscription Done) using `device_skey` as the unit of analysis. Visualised as both absolute user counts and % of app opens, broken down by **platform** (Android vs Apple) and **country**.

Key finding: 89% of devices drop off before even reaching the registration screen — the single biggest opportunity in the funnel.

### Part 2 — Registration Deep Dive
Measures registration completion rate (`registration_done / registration_open`) segmented by platform and country.

- Apple: **71.5%** vs Android: **51.0%** (20pp gap)
- Vietnam leads at **75.6%**, Brazil lowest at **49.6%**

### Part 3 — Behavioral Analysis
Three sub-analyses:

| Section | What it measures |
|---|---|
| 3a. Source Analysis | Which in-app trigger surfaces the paywall and at what conversion rate |
| 3b. New vs Returning | Funnel comparison between first-install and returning devices |
| 3c. Session Depth | Editing actions before paywall exposure → subscription conversion rate |

### Part 4 — Recommendations
Product recommendations for Q1 2024 with expected impact and measurement plan, plus limitations and additional data wishlist.

---

## Bonus Sections

### Bonus 1 — Statistical Significance: Subscription CVR
Chi-square tests for subscription conversion rate differences between Android vs Apple and across all 4 countries.

### Bonus 2 — Statistical Significance: Registration Rate *(new)*
Same chi-square framework applied to **registration completion rate** — tests whether the Android/Apple gap and country differences are statistically significant or could be due to chance.

### Bonus 3 — Funnel Improvement ROI *(new)*
Business-impact model answering: *"If we bring Android registration to Apple's level, how many extra subscribers do we get?"*

Three scenarios modelled:
- **Baseline** — Android at current 51%
- **+5pp** — Android at 56%
- **Parity with Apple** — Android at ~72%

Each scenario outputs extra registered users, extra subscribers, and total subscriber lift — ready to use as an executive talking point.

### Bonus 4 — Sankey Diagram *(new)*
Full funnel visualised as a Sankey flow diagram. Each band's width is proportional to user volume; drop-off flows are coloured red. More interpretable than bar charts for showing *where* the funnel leaks.

### Bonus 5 — Time-to-Convert Analysis *(new)*
Measures how many **sessions** and **days** pass between a user's first app open and their subscription. Reveals whether subscribers convert impulsively (session 1) or after multiple return visits — informs paywall timing strategy.

Output includes:
- Median / mean days and sessions to subscribe
- Distribution histograms
- Session bucket breakdown (1, 2, 3, 4–5, 6+ sessions)

### Bonus 6 — Cohort Retention
Day-over-day retention curve for new installs (D0 through D13).

---

## Key Numbers (2-week snapshot)

| Metric | Value |
|---|---|
| Unique devices (app opens) | 38,730 |
| Reached registration screen | 4,099 (10.6%) |
| Overall registration completion | ~56% |
| Subscription conversion (overall) | 0.24% |
| Total subscribers | 92 |

---

## Output Files

Running all cells produces the following PNGs alongside the notebook:

| File | Content |
|---|---|
| `funnel_overall.png` | Absolute + % funnel bar charts |
| `funnel_platform.png` | Funnel by Android vs Apple |
| `funnel_country.png` | Funnel by BR/VN/EG/DE |
| `registration_rates.png` | Registration completion rate by platform & country |
| `source_analysis.png` | Paywall source volume + conversion rate |
| `new_vs_returning.png` | Funnel line chart: new installs vs returning |
| `session_depth.png` | Editing depth before offer → conversion |
| `retention_curve.png` | D0–D13 retention for new installs |
| `roi_registration.png` | ROI scenario bar charts *(new)* |
| `sankey_funnel.png` | Sankey flow diagram *(new)* |
| `time_to_convert.png` | Days + sessions to subscription histograms *(new)* |
