---
Difficulty: Easy
Date: 2025-07-29
---

# 2205. The Number of Users That Are Eligible for Discount

## Problem Understanding

This problem asks us to count users who are eligible for a discount based on these criteria:

1. They made a purchase within a specified date range (`startDate` to `endDate` inclusive)
2. The purchase amount is at least `minAmount`

We need to count distinct users who meet both conditions.

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT COUNT(DISTINCT user_id) AS user_cnt
FROM Purchases
WHERE amount >= minAmount
AND time_stamp >= startDate
AND time_stamp < DATE_ADD(endDate, INTERVAL 1 DAY)
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
