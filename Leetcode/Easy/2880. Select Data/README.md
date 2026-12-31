---
Difficulty: Easy
Date: 2025-07-29
---

# 2880. Select Data

## Problem

Given a pandas `DataFrame` named `students` with columns `student_id`, `name`, and `age`, select and return the `name` and `age` columns for the student where `student_id == 101`.

## Solution

### Approach

Filter rows with boolean indexing `students['student_id'] == 101` and select `['name', 'age']` via `.loc`.

### Python (Pandas) Solution

```python
import pandas as pd

def selectData(students: pd.DataFrame) -> pd.DataFrame:
    return students.loc[students['student_id'] == 101, ['name', 'age']]
```

### Edge Cases & Review Notes

- Using `.loc` avoids `SettingWithCopyWarning`.
- Returns an empty DataFrame with both columns if `student_id == 101` is absent.
