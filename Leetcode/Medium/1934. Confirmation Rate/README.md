---
Difficulty: Medium
Date: 2025-07-29
---

# 1934. Confirmation Rate

## Problem

Calculate the confirmation rate for every signed-up user. The confirmation rate is the count of `'confirmed'` messages divided by the total number of requested confirmation messages, rounded to **2 decimal places**. Users who never requested a confirmation have a rate of `0`.

**Tables:**

- **`Signups`**: `user_id` (`int`, PK), `time_stamp` (`datetime`)
- **`Confirmations`**: `user_id` (`int`), `time_stamp` (`datetime`), `action` (`enum('confirmed', 'timeout')`)

**Output:**
Return `user_id` and `confirmation_rate` in any order.

## Solution

### Approach

`LEFT JOIN` `Signups` to `Confirmations` on `user_id` and compute `ROUND(AVG(IF(c.action = 'confirmed', 1, 0)), 2)` grouped by `user_id`.

### Reference SQL Solution

```sql
SELECT
    s.user_id,
    ROUND(
        COALESCE(AVG(CASE WHEN c.action = 'confirmed' THEN 1.0 ELSE 0.0 END), 0),
        2
    ) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
  ON s.user_id = c.user_id
GROUP BY s.user_id;
```

### Edge Cases & Review Notes

- Use `LEFT JOIN` so users with zero confirmation requests appear with `0.00`.
- Avoid division by zero when a user has no rows in `Confirmations`.
