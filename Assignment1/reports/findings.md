# Assignment 1 — Findings

## Q1 — Frailty Dataset

### Summary (numeric columns)

|                |   count |       mean |        std |      min |      25% |      50% |      75% |      max |
|:---------------|--------:|-----------:|-----------:|---------:|---------:|---------:|---------:|---------:|
| Age            |       3 |  46.6667   | 17.5594    |  30      |  37.5    |  45      |  55      |  65      |
| Height         |       3 |  67.3333   |  3.05505   |  64      |  66      |  68      |  69      |  70      |
| Weight         |       3 | 153.333    | 25.1661    | 130      | 140      | 150      | 165      | 180      |
| Grip_kg        |       3 |  24.3333   |  6.02771   |  18      |  21.5    |  25      |  27.5    |  30      |
| Height_m       |       3 |   1.71027  |  0.0775983 |   1.6256 |   1.6764 |   1.7272 |   1.7526 |   1.778  |
| Weight_kg      |       3 |  69.5508   | 11.4152    |  58.967  |  63.5029 |  68.0389 |  74.8427 |  81.6466 |
| BMI            |       3 |  23.7333   |  3.17412   |  21.52   |  21.915  |  22.31   |  24.84   |  27.37   |
| Frailty_binary |       3 |   0.333333 |  0.57735   |   0      |   0      |   0      |   0.5    |   1      |

### Correlation

Pearson correlation between **Grip_kg** and **Frailty_binary**: **-0.910**.
Interpretation: Negative correlation means higher grip strength associates with lower frailty probability.

## Q2 — Student Performance

#### V1 — Gender boxplots (math vs reading)
Avg reading: 72.6 (F) vs 65.5 (M); Avg math: 63.6 (F) vs 68.7 (M).
Reading tends to exceed math for both genders; distributions overlap strongly, so gender alone is a weak predictor.

#### V2 — Test preparation and math
Mean math: 69.7 (completed) vs 64.1 (none).
Preparation is associated with higher math scores on average, but variability remains large.

#### V3 — Lunch type and average performance
Group means — free/reduced: 62.2, standard: 70.8.
Standard lunch typically shows higher averages than free/reduced; differences may reflect socioeconomic factors.

#### V4 — Subject correlations
Correlations range from 0.80 to 1.00; strong positive associations across subjects.

#### V5 — Math vs Reading by test prep
Best-fit lines by prep groups: none: slope=0.86, n=642; completed: slope=0.84, n=358. Positive slope overall; prep may shift level/slope.

