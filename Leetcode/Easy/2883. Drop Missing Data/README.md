---
Difficulty: Easy
Date: 2025-07-29
---

# 2883. Drop Missing Data

## Problem

Given a pandas `DataFrame` named `students` with columns `student_id`, `name`, and `age`, drop any row where the `name` column is missing (`NaN` / `None`).

## Solution

### Approach

Use `dropna(subset=['name'])` so only rows missing a `name` are removed.

### Python (Pandas) Solution

```python
import pandas as pd

def dropMissingData(students: pd.DataFrame) -> pd.DataFrame:
    return students.dropna(subset=['name'])
```

### Edge Cases & Review Notes

- Rows with missing `age` or other columns are preserved.
- Handles both `None` and `np.nan`.
