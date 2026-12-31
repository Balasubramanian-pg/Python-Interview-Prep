---
Difficulty: Medium
Date: 2025-07-29
---

# 2228. Users With Two Purchases Within Seven Days

## Problem Understanding

This problem asks us to find users who have made any two purchases that are at most 7 days apart. This means we need to:

1. Find all pairs of purchases for each user
2. Calculate the date difference between each pair
3. Select users who have at least one pair with a date difference ≤ 7 days
4. Order the results by user_id

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id < p2.purchase_id
WHERE ABS(DATEDIFF(p1.purchase_date, p2.purchase_date)) BETWEEN 0 AND 7
ORDER BY p1.user_id
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
