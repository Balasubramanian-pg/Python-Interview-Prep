---
Difficulty: Easy
Date: 2025-07-29
---

# 2877. Create a DataFrame from List

## Problem

Write a function that accepts a 2D list `student_data` containing `[student_id, age]` pairs and returns a pandas `DataFrame` with two columns named `student_id` and `age`, preserving the original row order.

## Solution

### Approach

Pass the 2D list directly to `pd.DataFrame` with explicit column names `['student_id', 'age']`.

### Python (Pandas) Solution

```python
import pandas as pd

def createDataframe(student_data: list[list[int]]) -> pd.DataFrame:
    return pd.DataFrame(student_data, columns=['student_id', 'age'])
```

### Edge Cases & Review Notes

- Handles an empty input list gracefully (returns an empty DataFrame with both columns).
- Preserves input row ordering and integer types.
