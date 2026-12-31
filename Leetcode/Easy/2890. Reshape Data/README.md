# 2890. Reshape Data

## Problem

*(LeetCode 2890 — **Reshape Data: Melt**)*

Given a wide pandas `DataFrame` named `report` with columns `product`, `quarter_1`, `quarter_2`, `quarter_3`, and `quarter_4`, reshape (unpivot) it into long format with columns `product`, `quarter`, and `sales`.

## Solution

### Approach

Use `pd.melt` with `id_vars=['product']`, `var_name='quarter'`, and `value_name='sales'` to unpivot wide data to long format.

### Python (Pandas) Solution

```python
import pandas as pd

def meltTable(report: pd.DataFrame) -> pd.DataFrame:
    return pd.melt(
        report,
        id_vars=['product'],
        var_name='quarter',
        value_name='sales',
    )
```

### Edge Cases & Review Notes

- Explicitly naming `var_name` and `value_name` keeps the output schema deterministic.
- Preserves all quarter rows including `NaN` sales if present.
