---
Difficulty: Medium
Date: 2025-07-29
---

# 1951. All the Pairs With the Maximum Number of Common Followers

## Problem Understanding

This problem asks us to:

1. Find all pairs of users and count their common followers
2. Identify the maximum count of common followers
3. Return all pairs that have this maximum count
4. Ensure user1_id < user2_id in our output

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH CommonFollowers AS (
    SELECT r1.user_id AS user1_id, r2.user_id AS user2_id, COUNT(*) AS cnt
    FROM Relations r1
    JOIN Relations r2 ON r1.follower_id = r2.follower_id AND r1.user_id < r2.user_id
    GROUP BY r1.user_id, r2.user_id
)
SELECT user1_id, user2_id
FROM CommonFollowers
WHERE cnt = (SELECT MAX(cnt) FROM CommonFollowers)
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
