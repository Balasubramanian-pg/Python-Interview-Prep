---
Difficulty: Easy
Date: 2025-07-29
---

# 1083. Sales Analysis II

## Buyers Who Purchased S8 but Not iPhone

Let me solve this problem step by step while explaining my thought process.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT DISTINCT s1.buyer_id
FROM Sales s1
JOIN Product p1 ON s1.product_id = p1.product_id
LEFT JOIN (
    SELECT s2.buyer_id
    FROM Sales s2
    JOIN Product p2 ON s2.product_id = p2.product_id
    WHERE p2.product_name = 'iPhone'
) iPhone_buyers ON s1.buyer_id = iPhone_buyers.buyer_id
WHERE p1.product_name = 'S8'
AND iPhone_buyers.buyer_id IS NULL;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
