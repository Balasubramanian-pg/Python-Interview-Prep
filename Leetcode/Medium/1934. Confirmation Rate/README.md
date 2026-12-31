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
