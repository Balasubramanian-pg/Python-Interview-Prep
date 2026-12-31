---
Difficulty: Hard
Date: 2025-07-29
---

# 1917. Leetcodify Friends Recommendations

## Problem Understanding

We need to recommend friends to users based on these criteria:

1. Users are not already friends
2. Users listened to the same 3 or more different songs on the same day

The recommendations are unidirectional, so if user X should be recommended to user Y, we need separate rows for both directions.

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH user_listens AS (
    SELECT
        user_id,
        day,
        song_id
    FROM Listens
    GROUP BY user_id, day, song_id
),
friendship_both_ways AS (
    SELECT user1_id AS user1_id, user2_id AS user2_id FROM Friendship
    UNION
    SELECT user2_id AS user1_id, user1_id AS user2_id FROM Friendship
),
potential_recommendations AS (
    SELECT
        l1.user_id AS user_id,
        l2.user_id AS recommended_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id <> l2.user_id
    GROUP BY l1.user_id, l2.user_id, l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
SELECT DISTINCT
    pr.user_id,
    pr.recommended_id
FROM potential_recommendations pr
LEFT JOIN friendship_both_ways f ON
    pr.user_id = f.user1_id AND
    pr.recommended_id = f.user2_id
WHERE f.user1_id IS NULL
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
