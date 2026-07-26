# Notes — Section 4: EDA

## Mistakes I made
- Called `monthly_charges` left-skewed when it was right-skewed (skew = +1.16). Kept forgetting: **positive skew = tail on the right**, not left.
- Passed `data=` to plain `plt.scatter()` — that's a seaborn-only kwarg, matplotlib wants raw arrays/Series as positional args.
- `sns.pairplot()` without `vars=` tries to plot every numeric column → N×N grid, unreadable and slow. Always scope it.
- `sns.heatmap()` needs the correlation matrix, not the raw DataFrame. Passed `df_clean` directly first, which doesn't work.
- Mixed up `value_counts()` order in the pie chart — it sorts by frequency, not alphabetically or by insertion order, so my `labels=` list didn't match the actual slice order and would've shown the majority group as "Churned."
- Jumped to "no relationship" or "some relationship" from eyeballing a plot more than once (violin plot, KDE plot, line plot) instead of checking the number first. Every time I checked the actual mean/median/corr, the number told a clearer story than the plot did on its own.
- Median can completely hide a real difference if the underlying scale is coarse (satisfaction_score is 1–5 int) — mean caught what median missed.

## New concepts learned
- `sns.barplot()` default error bars = 95% CI on the mean, not standard deviation. Different libraries mean different things by "error bars" — check the docs, don't assume.
- Pair plots and heatmaps both trade off completeness for readability — pair plot caps out around 5-6 vars before it's unusable, heatmap scales better since it's just one grid, not N² scatter panels.
- `.corr()` matrix is symmetric with a useless diagonal (self-correlation = 1.0) — mask with `np.triu(..., k=1)` + `.where()` + `.stack()` to get a clean list of unique pairs.
- Relative gap between groups (percentage difference) can matter more than absolute median gap when comparing which feature "separates" churned vs not — num_support_calls had a smaller absolute gap than tenure but a much bigger *relative* one.

## Interview questions related to this topic
- What's the difference between a box plot and a violin plot? When would you prefer one over the other?
- Why can a bar chart of raw counts be misleading when comparing rates across groups of different sizes?
- How would you decide if a visual difference between two distributions is "real" vs noise?
- What are the failure modes of a pair plot as the number of features grows? How would you scale EDA to 30+ numeric columns?
- Why might median and mean disagree on whether two groups differ, and which should you trust?
- What does correlation actually tell you (and not tell you) about two variables?

## Best practices
- Always verify a visual impression with a groupby stat or a correlation number before writing a conclusion in a report.
- Scope pair plots to a handful of relevant columns (`vars=`), never pass the whole DataFrame.
- Check `value_counts()` output order before hardcoding labels for a pie/bar chart.
- Know each plotting function's default statistic (barplot = mean+CI, boxplot = median+IQR) before interpreting error bars/whiskers.
- When a feature looks like it has "no effect" in a coarse-scale plot, check both mean and median — they can disagree.
