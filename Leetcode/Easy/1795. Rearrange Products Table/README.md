---
Difficulty: Easy
Date: 2025-07-29
---

# 1795. Rearrange Products Table

## Rearranging Product Store Data into Rows

To solve this problem, I need to transform the wide format table (with store columns) into a long format table (with store rows), while excluding any product-store combinations where the price is NULL.

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    product_id,
    'store1' AS store,
    store1 AS price
FROM
    Products
WHERE
    store1 IS NOT NULL

UNION ALL

SELECT
    product_id,
    'store2' AS store,
    store2 AS price
FROM
    Products
WHERE
    store2 IS NOT NULL

UNION ALL

SELECT
    product_id,
    'store3' AS store,
    store3 AS price
FROM
    Products
WHERE
    store3 IS NOT NULL
ORDER BY
    product_id, store;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
