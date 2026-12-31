---
Difficulty: Medium
Date: 2025-07-29
---

# 2688. Find Active Users

## Problem

Identify **active users** — users who made a **second purchase within 7 days** (inclusive) of any other purchase they made.

**Table:**
- **`Users`**: `user_id` (`int`), `item` (`varchar`), `created_at` (`date`), `amount` (`int`) — may contain duplicate rows

**Output:**
Return distinct `user_id` values in any order.

## Solution

### Approach

Use `LAG(created_at)` partitioned by `user_id` ordered by `created_at` and filter for users with consecutive purchases `<= 7` days apart.

### Reference SQL Solution

```sql
WITH Ordered AS (
    SELECT
        user_id,
        created_at,
        LAG(created_at) OVER (PARTITION BY user_id ORDER BY created_at) AS prev_date
    FROM Users
)
SELECT DISTINCT user_id
FROM Ordered
WHERE prev_date IS NOT NULL
  AND DATEDIFF(created_at, prev_date) <= 7;
```

### Edge Cases & Review Notes

- Because duplicate rows are allowed, two identical purchases on the same day have `DATEDIFF = 0 <= 7` and count as active.
- Use `DISTINCT user_id` so each active user appears once.
