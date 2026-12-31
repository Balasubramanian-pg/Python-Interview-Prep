---
Difficulty: Hard
Date: 2025-07-29
---

# 2720. Popularity Percentage

Status: Not started
Difficulty: Hard
Category: Window Function
Sub Category:
  - Union
Question Link: https://leetcode.com/problems/popularity-percentage
**Description**

Table: `Friends`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH AllUsers AS ( ... ), -- from step 1
TotalUserCount AS ( ... ), -- from step 2
FriendshipList AS ( ... ), -- from step 3
FriendCounts AS ( ... ) -- from step 4
SELECT
    au.user1 AS user1, -- Get the user ID from our list of all users
    -- Calculate the percentage: (friend_count / total_user_count) * 100
    -- COALESCE handles users who might have 0 friends (though in this case they would still be in FriendCounts)
    -- Multiply by 100.0 to ensure decimal division
    -- Round to 2 decimal places
    ROUND(CAST(COALESCE(fc.friend_count, 0) AS DECIMAL) * 100.0 / (SELECT total_count FROM TotalUserCount), 2) AS percentage_popularity
FROM AllUsers au -- Start with the list of all possible users
LEFT JOIN FriendCounts fc ON au.user1 = fc.user_id -- Join with friend counts (LEFT JOIN ensures users with 0 friends are included)
ORDER BY au.user1 ASC; -- Order the final result by user ID ascending
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
