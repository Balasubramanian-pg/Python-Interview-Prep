---
Difficulty: Easy
Date: 2025-07-29
---

# 2885. Rename Columns

## Problem

Given a pandas `DataFrame` named `students`, rename its columns as follows:
- `id` → `student_id`
- `first` → `first_name`
- `last` → `last_name`
- `age` → `age_in_years`

## Solution

### Approach

Pass an explicit mapping dict to `students.rename(columns={...})`.

### Python (Pandas) Solution

```python
import pandas as pd

def renameColumns(students: pd.DataFrame) -> pd.DataFrame:
    return students.rename(columns={
        'id': 'student_id',
        'first': 'first_name',
        'last': 'last_name',
        'age': 'age_in_years',
    })
```

### Edge Cases & Review Notes

- Returns a new DataFrame by default without mutating the caller's object.
- Unmapped columns remain untouched.
