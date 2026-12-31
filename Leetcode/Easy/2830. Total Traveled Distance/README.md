---
Difficulty: Easy
Date: 2025-07-29
---

# 2830. Total Traveled Distance

## Problem

*(Note: This problem corresponds to LeetCode **2837. Total Traveled Distance**.)*

Given a `Users` table and a `Rides` table, compute the total distance traveled by each user. Users who have not taken any rides should still appear with a traveled distance of `0`.

**Tables:**

- **`Users`**: `user_id` (`int`, PK), `name` (`varchar`)
- **`Rides`**: `ride_id` (`int`, PK), `user_id` (`int`), `distance` (`int`)

**Output:**
Return `user_id`, `name`, and `traveled distance`, ordered by `user_id` ascending.

## Solution

### Approach

`LEFT JOIN` `Users` to `Rides` on `user_id`, sum `distance` with `COALESCE(..., 0)`, group by `user_id, name`, and order by `user_id ASC`.

### Reference SQL Solution

```sql
SELECT
    u.user_id,
    u.name,
    COALESCE(SUM(r.distance), 0) AS `traveled distance`
FROM Users u
LEFT JOIN Rides r
  ON u.user_id = r.user_id
GROUP BY u.user_id, u.name
ORDER BY u.user_id ASC;
```

### Edge Cases & Review Notes

- Use `LEFT JOIN` + `COALESCE(..., 0)` so users with zero rides appear with `0`.
- Note the exact column alias with a space: `traveled distance`.
