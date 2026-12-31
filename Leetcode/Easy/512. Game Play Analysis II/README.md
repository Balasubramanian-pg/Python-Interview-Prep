---
Difficulty: Easy
Date: 2025-07-29
---

# 512. Game Play Analysis II

Status: Not started
Difficulty: Easy
Category: Subquery
Sub Category:
  - Window Function
Question Link: https://leetcode.com/problems/game-play-analysis-ii/
**Description**

Table: `Activity`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedLogins AS (
        SELECT
            *,
            RANK() OVER (
                PARTITION BY player_id
                ORDER BY event_date
            ) AS login_rank
        FROM Activity
    )
    SELECT
        player_id,
        device_id
    FROM RankedLogins
    WHERE login_rank = 1;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
