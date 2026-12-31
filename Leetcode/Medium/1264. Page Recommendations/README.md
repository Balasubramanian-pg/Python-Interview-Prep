---
Difficulty: Medium
Date: 2025-07-29
---

# 1264. Page Recommendations

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Union
Question Link: https://leetcode.com/problems/page-recommendations
**Description**

Table: `Friendship`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH Friends AS (
    SELECT user1_id AS friend_id
    FROM Friendship
    WHERE user2_id = 1
    UNION
    SELECT user2_id AS friend_id
    FROM Friendship
    WHERE user1_id = 1
)
SELECT DISTINCT L.page_id AS recommended_page
FROM Likes L
JOIN Friends F ON L.user_id = F.friend_id
WHERE L.page_id NOT IN (
    SELECT page_id
    FROM Likes
    WHERE user_id = 1
);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
