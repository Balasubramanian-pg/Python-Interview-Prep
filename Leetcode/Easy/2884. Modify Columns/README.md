---
Difficulty: Easy
Date: 2025-07-29
---

# 2884. Modify Columns

## Problem

Given a pandas `DataFrame` named `employees` with columns `name` and `salary`, modify the `salary` column in place by multiplying every employee's salary by `2`, and return the `DataFrame`.

## Solution

### Approach

Multiply the `salary` column in place using vectorized arithmetic (`employees['salary'] *= 2`).

### Python (Pandas) Solution

```python
import pandas as pd

def modifySalaryColumn(employees: pd.DataFrame) -> pd.DataFrame:
    employees['salary'] = employees['salary'] * 2
    return employees
```

### Edge Cases & Review Notes

- Preserves column order and other columns.
- Vectorized operation is much faster than `apply`.
