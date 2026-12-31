---
Difficulty: Hard
Date: 2025-07-29
---

# 1892. Page Recommendations II

## Problem Understanding

This problem asks us to recommend pages to users based on these criteria:

1. A page is recommended to a user if at least one of their friends likes it
2. A page should not be recommended if the user already likes it
3. We need to count how many friends of each user like each recommended page
4. Return all recommendations for all users

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH all_friendships AS (
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user_id,
    l.page_id,
    COUNT(DISTINCT f.friend_id) AS friends_likes
FROM all_friendships f
JOIN Likes l ON f.friend_id = l.user_id
LEFT JOIN Likes user_likes ON f.user_id = user_likes.user_id AND l.page_id = user_likes.page_id
WHERE user_likes.user_id IS NULL
GROUP BY f.user_id, l.page_id
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
