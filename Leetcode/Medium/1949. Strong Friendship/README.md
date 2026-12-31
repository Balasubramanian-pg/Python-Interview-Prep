---
Difficulty: Medium
Date: 2025-07-29
---

# 1949. Strong Friendship

## Problem Understanding

This problem asks us to find pairs of friends who have at least 3 common friends (a "strong friendship"). We need to:

1. Identify each friendship pair
2. Count how many common friends they have
3. Filter for pairs with at least 3 common friends

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `UNION` to combine result sets.

### Reference SQL Solution

```sql
SELECT a.user1_id, a.user2_id, c.user_id AS common_friend
FROM Friendship a
JOIN (
    -- Create a flattened view of all friendships
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
) b ON a.user1_id = b.user_id
JOIN (
    -- Create a flattened view of all friendships
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
) c ON a.user2_id = c.user_id AND b.friend_id = c.friend_id
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
