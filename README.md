# Machine Learning Practice

**Reviewer summary:** In-progress learning record. The synthetic 12,150-row dataset is deliberately messy, and completed sections demonstrate inspection, cleaning and evidence-checked EDA. Model training and evaluation remain pending; see the progress tracker for current completion.

Solving ML problems LeetCode-style — one dataset, difficulty ramping from beginner to expert, every problem reviewed and scored before moving to the next.

**Format:** each problem gets code review, bugs called out, a score out of 100, and a full re-attempt loop until it's correct. No solutions handed to me unless I ask.

See [Progress.md](Progress.md) for the running tracker and [Roadmap.md](Roadmap.md) for what's done vs pending.

## Dataset
**Customer Churn** (telecom, synthetic) — 12,150 rows × 29 columns. Built messy on purpose: missing values, duplicate rows, mixed date formats, currency-as-string column, inconsistent text casing, class imbalance (~18% churn), a leakage column, and both real and fake correlations. Notebook: [`notebooks/ML_Practice.ipynb`](notebooks/ML_Practice.ipynb).

## Sections

| # | Section | Status | Notes |
|---|---|---|---|
| 1 | Dataset Loading | ✅ Done | [notes](docs/section1_notes.md) |
| 2 | Data Inspection | ✅ Done | [notes](docs/section2_notes.md) |
| 3 | Cleaning | ✅ Done | [notes](docs/section3_notes.md) |
| 4 | Exploratory Data Analysis | ✅ Done | [notes](docs/section4_notes.md) |
| 5 | Feature Engineering | ⬜ Pending | |
| 6 | Data Splitting | ⬜ Pending | |
| 7 | Model Building | ⬜ Pending | |
| 8 | Evaluation | ⬜ Pending | |
| 9 | Model Improvement | ⬜ Pending | |
| 10 | Final Challenge | ⬜ Pending | |

## Skills demonstrated so far
- pandas: vectorized masking, groupby/transform, dtype fixing, text standardization, missing-value strategy selection
- EDA: matplotlib + seaborn (histogram, box, violin, KDE, scatter, pair plot, heatmap, bar, pie, line), always backed by a numeric check (groupby mean/median, correlation) before drawing conclusions
- Recognizing signal vs. noise in features before modeling even starts

## Setup
```
pip install -r requirements.txt
```


[Author profile](https://github.com/gaurav-nikam-ds)
