---
Difficulty: Medium
Date: 2025-07-29
---

# 1164. Product Price at a Given Date

## Problem

Find the price of **all products** on **`2019-08-16`**. Assume every product starts with a default price of **`10`** before its first recorded price change.

**Table:**
- **`Products`**: `product_id` (`int`), `new_price` (`int`), `change_date` (`date`) — PK `(product_id, change_date)`

**Output:**
Return `product_id` and `price` in any order.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT p1.product_id,
       COALESCE(p1.new_price, 10) AS price
FROM (SELECT DISTINCT product_id FROM Products) all_products
LEFT JOIN (
    SELECT p1.product_id, p1.new_price
    FROM Products p1
    JOIN (
        SELECT product_id, MAX(change_date) as max_date
        FROM Products
        WHERE change_date <= '2019-08-16'
        GROUP BY product_id
    ) p2 ON p1.product_id = p2.product_id AND p1.change_date = p2.max_date
) p1 ON all_products.product_id = p1.product_id
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
