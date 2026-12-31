---
Difficulty: Easy
Date: 2025-07-29
---

# 1142. User Activity for the Past 30 Days II

## SQL Challenge: Calculating Average Sessions Per User

Let me guide you through solving this problem step by step, explaining the concepts and SQL techniques needed to arrive at the correct solution.

## Understanding the Problem Requirements

We need to:

1. Find the average number of sessions per user
2. Only consider sessions within a 30-day period ending on 2019-07-27 (inclusive)
3. Round the result to 2 decimal places
4. Count each session only once regardless of how many activities occurred in it

Let's first determine the date range we're interested in:

- End date: 2019-07-27
- Start date: 30 days before = 2019-06-28

## Conceptual Approach

To solve this problem, we need to:

1. Filter activities to only those within our date range
2. Count distinct sessions for each user
3. Calculate the average number of sessions across all users

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH UserSessions AS (
    SELECT
        user_id,
        COUNT(DISTINCT session_id) AS session_count
    FROM Activity
    WHERE DATEDIFF('2019-07-27', activity_date) < 30
    GROUP BY user_id
)

SELECT IFNULL(ROUND(AVG(session_count), 2), 0) AS average_sessions_per_user
FROM UserSessions
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
