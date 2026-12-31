---
Difficulty: Easy
Date: 2025-07-29
---

# 2230. The Users That Are Eligible for Discount

## Problem Understanding

This problem asks us to find users who are eligible for a discount based on these criteria:

1. They made a purchase within a specified date range (`startDate` to `endDate` inclusive)
2. The purchase amount is at least `minAmount`

We need to return the user IDs in ascending order.

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT user_id
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp < '2022-03-21 00:00:00'
ORDER BY user_id
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
