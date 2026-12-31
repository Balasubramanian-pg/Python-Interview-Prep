---
Difficulty: Hard
Date: 2025-07-29
---

# 1919. Leetcodify Similar Friends

## Problem Understanding

This problem asks us to find "similar friends" based on these criteria:

1. The users must be friends (already connected in the Friendship table)
2. They must have listened to 3 or more of the same songs on the same day
3. The output should maintain the ordering where user1_id < user2_id

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH user_listens AS (
    SELECT
        user_id,
        song_id,
        day
    FROM Listens
    GROUP BY user_id, song_id, day
),
common_listens AS (
    SELECT
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END AS user1_id,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END AS user2_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id <> l2.user_id
    GROUP BY
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END,
        l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
SELECT DISTINCT
    cl.user1_id,
    cl.user2_id
FROM common_listens cl
JOIN Friendship f ON
    cl.user1_id = f.user1_id AND
    cl.user2_id = f.user2_id
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
