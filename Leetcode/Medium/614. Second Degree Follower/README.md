---
Difficulty: Medium
Date: 2025-07-29
---

# 614. Second Degree Follower

## Write your MySQL query statement below
WITH
    T AS (
        SELECT f1.follower AS follower, f2.follower AS followee
        FROM
            Follow AS f1
            JOIN Follow AS f2 ON f1.follower = f2.followee
    )
SELECT follower, COUNT(DISTINCT followee) AS num
FROM T
GROUP BY 1
ORDER BY 1;

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    followee AS follower,
    COUNT(*) AS num
FROM
    Follow
WHERE
    followee IN (SELECT follower FROM Follow)
GROUP BY
    followee
ORDER BY
    follower;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
