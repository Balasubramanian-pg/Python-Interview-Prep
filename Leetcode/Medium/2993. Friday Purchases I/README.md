---
Difficulty: Medium
Date: 2025-07-29
---

# 2993. Friday Purchases I

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Floor
Question Link: https://leetcode.com/problems/friday-purchases-i
**Description**

Table: `Purchases`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results.

### Reference SQL Solution

```sql
WITH FridayPurchases AS (
    SELECT
        user_id, -- Keep for now, not needed in final sum
        purchase_date,
        amount_spend,
        -- Calculate the week number within November based on the day of the month
        FLOOR((DAY(purchase_date) - 1) / 7) + 1 AS week_of_month
    FROM Purchases
    WHERE DAYOFWEEK(purchase_date) = 6 -- Still filtering for Fridays
)
-- This CTE includes all Friday purchases and calculates which week of November each Friday falls into.
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
