---
Difficulty: Easy
Date: 2025-07-29
---

# 2887. Fill Missing Data

## Problem

Given a pandas `DataFrame` named `products` with columns `name`, `quantity`, and `price`, replace all missing values in the `quantity` column with `0` and return the `DataFrame`.

## Solution

### Approach

Use `fillna(0)` on the `quantity` column to replace missing entries with `0`.

### Python (Pandas) Solution

```python
import pandas as pd

def fillMissingValues(products: pd.DataFrame) -> pd.DataFrame:
    products['quantity'] = products['quantity'].fillna(0)
    return products
```

### Edge Cases & Review Notes

- Only fills missing values in `quantity`, leaving other columns unchanged.
- Avoids chained assignment warnings by assigning the Series back directly.
