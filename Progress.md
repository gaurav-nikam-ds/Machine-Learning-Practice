# Progress

## Streak & Totals
- Current Streak: 1 session (Sections 1–4 completed same run)
- Total Problems Solved: 26
- Easy: 15
- Medium: 11
- Hard: 0
- Expert: 0

## Sections Completed
| Section | Problems | Topic | Avg Score |
|---|---|---|---|
| 1 | 1–3 | Dataset Loading | 99 |
| 2 | 4–10 | Data Inspection | 96 |
| 3 | 11–15 | Cleaning | 98 |
| 4 | 16–26 | EDA | 97 |

## Topics Covered
- pandas I/O, dtype inspection, missing values, duplicates, cardinality
- Correlation matrix extraction (masking + stacking pattern)
- Skewness, IQR outlier detection, business-logic invalid record detection
- Dtype fixing (currency strings, mixed-format datetimes), text standardization
- Missing value imputation strategies (median/mode/mean/group-wise)
- matplotlib + seaborn: histogram, countplot, boxplot, violinplot, kdeplot, scatterplot, pairplot, heatmap, barplot, pie chart, lineplot

## Models Mastered
- None yet (Section 7 — Model Building not reached)

## Libraries Used
- pandas, numpy, matplotlib, seaborn

## Weak Areas
- Interpreting plots without checking underlying numbers first (recurring across Section 4)
- Remembering to assign transformed Series back to the DataFrame column (recurring across Section 3)
- Positive/negative skew direction confusion

## Strong Areas
- Vectorized boolean masking (`.loc[mask, col] = value`) — picked up fast after Section 2/3
- Building reusable functions (IQR outlier detector in Problem 9)
- Willing to verify with a groupby/corr check when prompted — getting faster at reaching for this unprompted by end of Section 4

## Dataset Used
Customer Churn (synthetic, telecom) — 12,150 rows × 29 cols, includes missing values, duplicates, mixed dtypes, leakage column, class imbalance.

## Date
2026-07-26
