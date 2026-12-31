---
Difficulty: Easy
Date: 2025-07-29
---

# 2879. Display the First Three Rows

## Problem

Given a pandas `DataFrame` named `employees`, return a `DataFrame` containing only the first **3 rows**.

## Solution

### Approach

Use `DataFrame.head(3)` to slice the first three rows cleanly.

### Python (Pandas) Solution

```python
import pandas as pd

def selectFirstRows(employees: pd.DataFrame) -> pd.DataFrame:
    return employees.head(3)
```

### Edge Cases & Review Notes

- If `employees` has fewer than 3 rows, `head(3)` returns all available rows without raising.
- Does not mutate the input DataFrame.
