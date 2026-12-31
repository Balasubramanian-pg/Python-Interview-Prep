---
Difficulty: Medium
Date: 2025-07-29
---

# 1355. Activity Participants

## Problem Understanding

The task is to:

1. Count how many people participate in each activity
2. Identify activities that don't have the maximum number of participants
3. Identify activities that don't have the minimum number of participants
4. Return activities that satisfy both conditions (neither max nor min)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedActivities AS (
    SELECT
        activity,
        COUNT(*) AS participant_count,
        DENSE_RANK() OVER (ORDER BY COUNT(*)) AS rank_asc,
        DENSE_RANK() OVER (ORDER BY COUNT(*) DESC) AS rank_desc
    FROM Friends
    GROUP BY activity
)
SELECT activity
FROM RankedActivities
WHERE rank_asc > 1 AND rank_desc > 1;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
