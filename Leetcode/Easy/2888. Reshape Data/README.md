# 2888. Reshape Data

## Problem

*(LeetCode 2888 — **Reshape Data: Concatenate**)*

Given two pandas `DataFrame`s `df1` and `df2` with identical columns (`student_id`, `name`, `age`), concatenate them vertically (row-wise) into a single `DataFrame`.

## Solution

### Approach

Use `pd.concat([df1, df2], ignore_index=True)` to stack both DataFrames vertically.

### Python (Pandas) Solution

```python
import pandas as pd

def concatenateTables(df1: pd.DataFrame, df2: pd.DataFrame) -> pd.DataFrame:
    return pd.concat([df1, df2], ignore_index=True)
```

### Edge Cases & Review Notes

- `ignore_index=True` resets the row index cleanly to `0..n-1`.
- Columns are aligned by name even if order differs.
