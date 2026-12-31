---
Difficulty: Medium
Date: 2025-07-29
---

# 2854. Rolling Average Steps

Status: Not started
Difficulty: Easy
Category: CTE
Sub Category:
  - Round
Question Link: https://leetcode.com/problems/rolling-average-steps
**Description**

Table: `Steps`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RollingCalculations AS (
    SELECT
        user_id,
        steps_date,
        steps_count,
        -- Calculate the sum of steps over the current row and the 2 preceding rows for the same user
        SUM(steps_count) OVER (
            PARTITION BY user_id
            ORDER BY steps_date
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ) AS sum_steps_3_days,
        -- Count the number of rows in the same window
        COUNT(steps_count) OVER ( -- Or COUNT(*) here, as steps_count is non-null
            PARTITION BY user_id
            ORDER BY steps_date
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ) AS count_days_in_window
    FROM Steps
    -- Ordering the base data is good practice, but the window frame is defined by OVER clause
    -- ORDER BY user_id, steps_date -- Removed here to focus on the CTE output only
)
-- This CTE calculates the sum and count of steps within the 3-day rolling window for each transaction date.
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
