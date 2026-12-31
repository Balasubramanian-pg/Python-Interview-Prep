---
Difficulty: Easy
Date: 2025-07-29
---

# 2886. Change Data Type

## Problem

Given a pandas `DataFrame` named `students` with columns `student_id`, `name`, `age`, and `grade` (stored as float), convert the `grade` column to integer (`int`) type and return the `DataFrame`.

## Solution

### Approach

Cast the `grade` column to integer using `.astype(int)`.

### Python (Pandas) Solution

```python
import pandas as pd

def changeDatatype(students: pd.DataFrame) -> pd.DataFrame:
    students['grade'] = students['grade'].astype(int)
    return students
```

### Edge Cases & Review Notes

- Assumes `grade` has no `NaN` values (otherwise use nullable `'Int64'`).
- Truncates toward zero when converting floats to `int`.
