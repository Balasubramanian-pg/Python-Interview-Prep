---
Difficulty: Easy
Date: 2025-07-29
---

# 2881. Create a New Column

## Problem

Given a pandas `DataFrame` named `employees` with columns `name` and `salary`, add a new column named `bonus` whose value is double each employee's `salary`, and return the updated `DataFrame`.

## Solution

### Approach

Assign a vectorized column `employees['bonus'] = employees['salary'] * 2` and return the DataFrame.

### Python (Pandas) Solution

```python
import pandas as pd

def createBonusColumn(employees: pd.DataFrame) -> pd.DataFrame:
    employees['bonus'] = employees['salary'] * 2
    return employees
```

### Edge Cases & Review Notes

- Vectorized multiplication runs efficiently across large Series.
- Works identically for integer and float salaries.
