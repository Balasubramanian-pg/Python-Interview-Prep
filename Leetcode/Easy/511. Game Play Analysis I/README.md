---
Difficulty: Easy
Date: 2025-07-29
---

# 511. Game Play Analysis I

## Finding First Login Date for Each Player

To solve this problem, I need to identify the earliest login date (first_login) for each player in the Activity table. This requires grouping records by player_id and finding the minimum event_date for each group.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    player_id,
    MIN(event_date) AS first_login
FROM
    Activity
GROUP BY
    player_id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
