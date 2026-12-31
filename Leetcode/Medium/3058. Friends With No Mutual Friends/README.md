---
Difficulty: Medium
Date: 2025-07-29
---

# 3058. Friends With No Mutual Friends

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/friends-with-no-mutual-friends
**Description**

Table: `Friends`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH NormalizedFriends AS (
    SELECT
        LEAST(user_id1, user_id2) AS user_id1,
        GREATEST(user_id1, user_id2) AS user_id2
    FROM Friends
),
AllConnections AS (
    SELECT user_id1 AS user_id, user_id2 AS friend FROM Friends
    UNION
    SELECT user_id2 AS user_id, user_id1 AS friend FROM Friends
),
Mutuals AS (
    SELECT
        LEAST(a.user_id, b.user_id) AS user_id1,
        GREATEST(a.user_id, b.user_id) AS user_id2,
        a.friend AS mutual_friend
    FROM AllConnections a
    JOIN AllConnections b
        ON a.friend = b.friend
        AND a.user_id < b.user_id
),
HasMutualFriend AS (
    SELECT DISTINCT user_id1, user_id2
    FROM Mutuals
)
SELECT nf.user_id1, nf.user_id2
FROM NormalizedFriends nf
LEFT JOIN HasMutualFriend hmf
    ON nf.user_id1 = hmf.user_id1 AND nf.user_id2 = hmf.user_id2
WHERE hmf.user_id1 IS NULL
ORDER BY nf.user_id1, nf.user_id2;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
