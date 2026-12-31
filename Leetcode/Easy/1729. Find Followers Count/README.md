---
Difficulty: Easy
Date: 2025-07-29
---

# 1729. Find Followers Count

## Problem

For each user, return the total number of followers they have.

**Table:**
- **`Followers`**: `user_id` (`int`), `follower_id` (`int`) — PK `(user_id, follower_id)`

**Output:**
Return `user_id` and `followers_count`, ordered by `user_id ASC`.

## Solution

### Approach

Group `Followers` by `user_id`, count followers with `COUNT(follower_id)`, and order by `user_id ASC`.

### Reference SQL Solution

```sql
SELECT
    user_id,
    COUNT(follower_id) AS followers_count
FROM Followers
GROUP BY user_id
ORDER BY user_id ASC;
```

### Edge Cases & Review Notes

- `(user_id, follower_id)` is the primary key, so rows are already unique per pair.
- Ensure output is sorted by `user_id` ascending.
