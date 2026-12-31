---
Difficulty: Hard
Date: 2025-07-29
---

# 3061. Calculate Trapping Rain Water

Status: Not started
Difficulty: Hard
Category: Window Function
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/calculate-trapping-rain-water
**Description**

Table: Heights

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH MaxHeights AS (
    SELECT
        id,
        height,
        -- Calculate maximum height to the left of the current bar
        MAX(height) OVER (PARTITION BY 1 ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS left_max,
        -- Calculate maximum height to the right of the current bar
        MAX(height) OVER (PARTITION BY 1 ORDER BY id DESC ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING) AS right_max
    FROM Heights
)

SELECT
    SUM(
        -- Water trapped is the minimum of left_max and right_max minus the height of the current bar
        GREATEST(LEAST(left_max, right_max) - height, 0)
    ) AS total_trapped_water
FROM MaxHeights;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
