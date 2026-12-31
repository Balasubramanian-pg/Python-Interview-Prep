---
Difficulty: Medium
Date: 2025-07-29
---

# 534. Game Play Analysis III

## SQL Insert Statements for Activity Table
    
    Here are the SQL commands to create and populate the `Activity` table with the provided data:

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
        player_id,
        event_date,
        SUM(games_played) OVER (
            PARTITION BY player_id
            ORDER BY event_date
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS games_played_so_far
    FROM
        Activity
    ORDER BY
        player_id,
        event_date;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
