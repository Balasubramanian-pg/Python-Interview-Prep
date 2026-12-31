---
Difficulty: Easy
Date: 2025-07-29
---

# 2891. Method Chaining

## Problem

Given a pandas `DataFrame` named `animals` with columns `name`, `species`, `age`, and `weight`, return a single-column `DataFrame` containing the `name` of all animals weighing strictly more than `100`, sorted by `weight` in **descending** order.

## Solution

### Approach

Chain filtering (`weight > 100`), sorting (`weight` descending), and selecting the single-column DataFrame `[['name']]`.

### Python (Pandas) Solution

```python
import pandas as pd

def findHeavyAnimals(animals: pd.DataFrame) -> pd.DataFrame:
    return (
        animals[animals['weight'] > 100]
        .sort_values(by='weight', ascending=False)[['name']]
    )
```

### Edge Cases & Review Notes

- Double brackets `[['name']]` return a `DataFrame`, not a `Series`.
- Strictly greater than `100` excludes animals with `weight == 100`.
