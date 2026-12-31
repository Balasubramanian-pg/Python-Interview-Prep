---
Difficulty: Medium
Date: 2025-07-29
---

# 1549. The Most Recent Orders for Each Product

## Problem Analysis

We need to:

1. Find the most recent order date for each product
2. Return all orders that occurred on that most recent date for each product
3. Sort the results by product_name, then product_id, then order_id

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RecentProductOrders AS (
    SELECT
        p.product_name,
        p.product_id,
        o.order_id,
        o.order_date,
        RANK() OVER (
            PARTITION BY p.product_id
            ORDER BY o.order_date DESC
        ) AS order_rank
    FROM
        Orders o
        JOIN Products p ON o.product_id = p.product_id
)
SELECT
    product_name,
    product_id,
    order_id,
    order_date
FROM
    RecentProductOrders
WHERE
    order_rank = 1
ORDER BY
    product_name, product_id, order_id;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
