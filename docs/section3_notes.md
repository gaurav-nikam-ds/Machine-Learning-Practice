# Notes — Section 3: Cleaning

## Mistakes I made
- `satisfaction_score` fill: used `df` instead of `df_clean` as the source, and `.mode()` without `[0]` — `.mode()` returns a Series (possible ties), not a scalar, so it doesn't work directly in `.fillna()`.
- Used `.median()` for `monthly_charges` when the task asked for `.mean()` — took multiple resubmissions before both fixes actually landed together.
- Biggest recurring bug this section: **computed a value but never assigned it back to the column.** Happened three times in a row on date conversion (`pd.to_datetime(...)` computed and discarded, column stayed as string).
- Age outlier fix: first attempt did `df_clean['age'] = df_clean['age'][mask].median()` — this overwrites the ENTIRE column with a single scalar, destroying every valid value. Needed `.loc[mask, 'age'] = np.nan` first, then fill, to only touch the invalid rows.
- Gender standardization: missed the leading-space variants (`" Male"`, `" Female"`) on the first pass since I only mapped exact known strings — dictionary mapping is fragile to variants I didn't anticipate.

## New concepts learned
- `.loc[row_mask, 'column'] = value` is the safe pattern for editing only specific rows — leaves everything else in the column untouched.
- Assignment vs computation: `pd.to_datetime(col)` or any transform function returns a new Series, it does NOT modify the original in place. Must explicitly write `df['col'] = transform(df['col'])`.
- `pd.to_datetime(..., format='mixed')` handles a column with multiple date string formats in one call, instead of needing multiple explicit format attempts.
- Grouped fill pattern: `df.groupby('group_col')['target_col'].transform(lambda x: x.fillna(x.median()))` — fills missing values using each group's own median, not the global one.
- Exhaustive dictionary mapping (`.replace({...})`) works but is fragile — a normalize-then-map approach (`.str.strip().str.lower()` then map) generalizes better to unseen variants.

## Interview questions related to this topic
- What's the danger of writing `df[col] = df[col][mask].median()` instead of using `.loc`?
- Why doesn't `pd.to_datetime(df['col'])` modify the DataFrame in place?
- How would you handle a column with genuinely inconsistent date formats?
- What's the tradeoff between exhaustive value mapping vs. normalize-then-map for text cleaning?
- Why fill missing values with a group-wise median instead of a global one? When does that matter?
- Why is it important to remove a leakage column before modeling, even if it seems like a well-intentioned feature?

## Best practices
- Always double-check: am I modifying the DataFrame I think I am, and did I actually assign the result back?
- Use `.loc[mask, col] = value` instead of chained indexing for targeted edits — chained indexing (`df[mask][col] = ...`) can silently fail or trigger `SettingWithCopyWarning`.
- Prefer normalize-then-map (strip + lowercase) over exhaustive dictionaries for text standardization when the exact set of messy variants isn't fully known in advance.
- Drop leakage columns as early as possible in cleaning, before they can accidentally get used downstream.
