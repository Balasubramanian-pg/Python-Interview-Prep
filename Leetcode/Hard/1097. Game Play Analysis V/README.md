---
Difficulty: Hard
Date: 2025-07-29
---

# 1097. Game Play Analysis V

## Day One Retention Analysis

Let me solve this problem step by step, sharing my thought process throughout.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
WITH InstallDates AS (
    SELECT
        player_id,
        MIN(event_date) AS install_dt
    FROM Activity
    GROUP BY player_id
)
SELECT
    i.install_dt,
    COUNT(i.player_id) AS installs,
    ROUND(
        SUM(
            CASE WHEN EXISTS (
                SELECT 1 FROM Activity a
                WHERE a.player_id = i.player_id
                AND a.event_date = DATE_ADD(i.install_dt, INTERVAL 1 DAY)
            ) THEN 1 ELSE 0 END
        ) / COUNT(i.player_id),
        2
    ) AS Day1_retention
FROM InstallDates i
GROUP BY i.install_dt;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
