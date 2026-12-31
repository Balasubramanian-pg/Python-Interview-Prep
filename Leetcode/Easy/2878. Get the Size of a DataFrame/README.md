---
Difficulty: Easy
Date: 2025-07-29
---

# 2878. Get the Size of a DataFrame

## Problem

Given a pandas `DataFrame` named `players`, return its dimensions as a two-element list `[number_of_rows, number_of_columns]`.

## Solution

### Approach

Read the `(rows, cols)` tuple from `players.shape` and convert it to a Python `list`.

### Python (Pandas) Solution

```python
import pandas as pd

def getDataframeSize(players: pd.DataFrame) -> list[int]:
    return list(players.shape)
```

### Edge Cases & Review Notes

- Runs in `O(1)` time without scanning rows.
- Returns `[0, n]` if the DataFrame has no rows.
