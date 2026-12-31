---
Difficulty: Easy
Date: 2025-07-29
---

# 2882. Drop Duplicate Rows

## Problem

Given a pandas `DataFrame` named `customers` with columns `customer_id`, `name`, and `email`, remove duplicate rows based on the `email` column, keeping only the **first** occurrence.

## Solution

### Approach

Call `drop_duplicates(subset='email', keep='first')` to keep only the first occurrence of each email.

### Python (Pandas) Solution

```python
import pandas as pd

def dropDuplicateEmails(customers: pd.DataFrame) -> pd.DataFrame:
    return customers.drop_duplicates(subset='email', keep='first')
```

### Edge Cases & Review Notes

- Preserves the first row's original `customer_id` and `name`.
- Does not mutate the input unless `inplace=True`.
