# Notes — Section 1: Dataset Loading

## Mistakes I made
- First attempt only checked `df.shape` and `df.dtypes`, forgot `df.columns` entirely.
- Wrote `df.shape` and `df.dtypes` as bare expressions in the same cell — only the last one auto-displays in Jupyter, so half the output silently didn't show.
- Used plain `df.describe()` without `include='all'` — silently drops every non-numeric column.

## New concepts learned
- Only the last expression in a Jupyter cell auto-displays — everything else needs `print()`.
- `describe(include='all')` mixes numeric stats (mean/std) and categorical stats (unique/top/freq) in one table, with NaN filling in whichever doesn't apply to that dtype.

## Interview questions related to this topic
- What's the difference between `df.head()` and `df.sample()`, and when would you use each?
- Why does `df.describe()` exclude non-numeric columns by default?
- How would you quickly get a first impression of data quality issues just from loading a dataset?

## Best practices
- Always `print()` explicitly instead of relying on cell auto-display when a cell has more than one thing to show.
- Use `describe(include='all')` as a default habit on first look at any new dataset, not just the numeric version.
