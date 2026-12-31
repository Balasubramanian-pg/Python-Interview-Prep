---
Difficulty: Medium
Date: 2025-07-29
---

# 1811. Find Interview Candidates

## Problem Understanding

The problem requires finding all "interview candidates" based on two conditions:

1. Users who won any medal (gold, silver, or bronze) in at least 3 consecutive contests
2. Users who won the gold medal in at least 3 different contests (not necessarily consecutive)

We need to query the `name` and `mail` of these users from the `Users` table.

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT name, mail
FROM Users
WHERE user_id IN (
    -- Users who won gold medal in at least 3 different contests
    SELECT gold_medal
    FROM Contests
    GROUP BY gold_medal
    HAVING COUNT(*) >= 3

    UNION

    -- Users who won any medal in 3 or more consecutive contests
    SELECT user_id
    FROM (
        SELECT
            user_id,
            contest_id,
            contest_id - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY contest_id) AS grp
        FROM (
            SELECT contest_id, gold_medal AS user_id FROM Contests
            UNION ALL
            SELECT contest_id, silver_medal AS user_id FROM Contests
            UNION ALL
            SELECT contest_id, bronze_medal AS user_id FROM Contests
        ) AS medals
    ) AS consecutive_check
    GROUP BY user_id, grp
    HAVING COUNT(*) >= 3
);
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
