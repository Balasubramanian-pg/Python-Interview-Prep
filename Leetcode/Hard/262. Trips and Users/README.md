---
Difficulty: Hard
Date: 2025-07-29
---

# 262. Trips and Users

## Problem

Calculate the daily **cancellation rate** of ride requests involving **unbanned users** (both client and driver must have `banned = 'No'`) for each day between **`2013-10-01`** and **`2013-10-03`** that has at least one trip. Round to **2 decimal places**.

**Tables:**
- **`Trips`**: `id` (`int`, PK), `client_id` (`int`), `driver_id` (`int`), `city_id` (`int`), `status` (`enum('completed', 'cancelled_by_driver', 'cancelled_by_client')`), `request_at` (`date`)
- **`Users`**: `users_id` (`int`, PK), `banned` (`enum('Yes', 'No')`), `role` (`enum('client', 'driver', 'partner')`)

**Output:**
Return `Day` and `Cancellation Rate` in any order.

## Solution

### Approach

Join `Trips` to `Users` twice (once for client, once for driver), filter to unbanned users and dates `2013-10-01`..`2013-10-03`, and compute the daily cancellation ratio rounded to 2 decimals.

### Reference SQL Solution

```sql
SELECT
    t.request_at AS Day,
    ROUND(
        SUM(CASE WHEN t.status != 'completed' THEN 1 ELSE 0 END) / COUNT(*),
        2
    ) AS `Cancellation Rate`
FROM Trips t
JOIN Users c
  ON t.client_id = c.users_id AND c.banned = 'No'
JOIN Users d
  ON t.driver_id = d.users_id AND d.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```

### Edge Cases & Review Notes

- Both client AND driver must have `banned = 'No'`.
- Note the exact column alias with a space: `Cancellation Rate`.
