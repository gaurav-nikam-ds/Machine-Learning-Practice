# Notes — Section 2: Data Inspection

## Mistakes I made
- Missing value check: printed unfiltered/unsorted output multiple times before actually filtering to non-zero columns — took several attempts to connect "compute → filter → sort → print" into one working chain instead of leaving pieces disconnected.
- Duplicate check: used `keep="first"` when I needed `keep=False` — `keep="first"` hides the original row and only shows the repeat, so it doesn't show "all occurrences" like the task asked.
- Unique values: tried `df.columns.unique().value_counts()` first — that operates on column *names*, not the data inside columns. Needed `df.select_dtypes(include='object').nunique()` instead.
- Correlation pairs: called `.stack()` on the unmasked `corr_matrix` instead of the masked version three times in a row — computed the mask, built `masked_corr`, then kept stacking the wrong variable.
- Skewness: used `exclude='object'` instead of `include=[np.number]` — the former still pulls in boolean columns, which don't really have meaningful skew.
- Invalid records: wrote `i < 0 and i > 120` in a loop — logically impossible (can't be both at once), needed `or`. Also looped row-by-row instead of using vectorized masks.

## New concepts learned
- `keep=False` in `duplicated()`/`drop_duplicates()` marks ALL occurrences in a duplicate group as True, not just the repeats.
- `select_dtypes(include='object')` vs `include=[np.number]` — dtype selection is precise and matters (bool sneaks into "not object").
- Correlation matrix masking pattern: `np.triu(np.ones(shape), k=1).astype(bool)` → `.where(mask)` → `.stack()` → filter/sort. Removes self-correlation and duplicate pairs in one clean pipeline.
- IQR outlier method: `Q1 - 1.5*IQR` / `Q3 + 1.5*IQR` bounds, same rule boxplots use for whiskers.
- Vectorized masks (`&`, `|` with parentheses) replace Python loops for row filtering — much faster, avoids per-row interpreter overhead.

## Interview questions related to this topic
- How do you find and remove duplicate rows in pandas, and what's the difference between `keep='first'`, `keep='last'`, and `keep=False`?
- Walk through how you'd extract only the strong correlation pairs from a correlation matrix without duplicates.
- What's the IQR method for outlier detection, and why 1.5× as the multiplier?
- Why is looping row-by-row in pandas considered bad practice? What's the alternative?
- What's the difference between a statistical outlier and a logically invalid value?

## Best practices
- Build multi-step pandas transformations incrementally: compute → filter → sort → print, checking each step actually feeds into the next.
- Prefer vectorized boolean masks over loops for anything row-level.
- Always double check which variable you're actually operating on when a pipeline has several intermediate DataFrames/Series with similar names.
