---
Difficulty: Hard
Date: 2025-07-29
---

# 571. Find Median Given Frequency of Numbers

## Problem

Find the **median** of all numbers in a dataset where each row specifies a value `num` and how many times (`frequency`) it appears. Round the result to **1 decimal place**.

**Table:**
- **`Numbers`**: `num` (`int`, PK), `frequency` (`int`)

**Output:**
Return `median`.

## Solution

### Approach

Compute cumulative frequencies from both directions (ascending and descending); a number contributes to the median if both cumulative sums are `>= total_count / 2`.

### Reference SQL Solution

```sql
WITH Bounds AS (
    SELECT
        num,
        frequency,
        SUM(frequency) OVER (ORDER BY num ASC) AS cum_asc,
        SUM(frequency) OVER (ORDER BY num DESC) AS cum_desc,
        SUM(frequency) OVER () AS total_cnt
    FROM Numbers
)
SELECT ROUND(AVG(num), 1) AS median
FROM Bounds
WHERE cum_asc >= total_cnt / 2.0
  AND cum_desc >= total_cnt / 2.0;
```

### Edge Cases & Review Notes

- Works for both even and odd total counts because `AVG(num)` averages the two middle values when even.
- Use `2.0` to avoid integer division.
