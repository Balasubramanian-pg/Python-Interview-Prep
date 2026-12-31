# 2889. Reshape Data

## Problem

*(LeetCode 2889 — **Reshape Data: Pivot**)*

Given a pandas `DataFrame` named `weather` with columns `city`, `month`, and `temperature`, pivot the data so that each row represents a `month`, each column represents a `city`, and the cell values are the corresponding `temperature`.

## Solution

### Approach

Call `weather.pivot(index='month', columns='city', values='temperature')` to reshape long data to wide format.

### Python (Pandas) Solution

```python
import pandas as pd

def pivotTable(weather: pd.DataFrame) -> pd.DataFrame:
    return weather.pivot(index='month', columns='city', values='temperature')
```

### Edge Cases & Review Notes

- Assumes each `(month, city)` pair is unique (use `pivot_table` if duplicates need aggregation).
- Missing combinations become `NaN`.
