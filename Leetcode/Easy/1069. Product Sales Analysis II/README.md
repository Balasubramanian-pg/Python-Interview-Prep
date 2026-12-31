---
Difficulty: Easy
Date: 2025-07-29
---

# 1069. Product Sales Analysis II

## Total Quantity Sold by Product

Let me solve this problem step by step while explaining my thought process.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    p.product_id,
    COALESCE(SUM(s.quantity), 0) AS total_quantity
FROM
    Product p
LEFT JOIN
    Sales s ON p.product_id = s.product_id
GROUP BY
    p.product_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
