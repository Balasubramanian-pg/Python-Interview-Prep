---
Difficulty: Medium
Date: 2025-07-29
---

# 1596. The Most Frequently Ordered Products for Each Customer

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
  - Order BY
Question Link: https://leetcode.com/problems/the-most-frequently-ordered-products-for-each-customer
**Description**

Table: `Customers`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH ProductFrequency AS (
    SELECT
        o.customer_id,
        o.product_id,
        COUNT(*) AS order_count
    FROM
        Orders o
    GROUP BY
        o.customer_id, o.product_id
),
MaxFrequency AS (
    SELECT
        customer_id,
        MAX(order_count) AS max_order_count
    FROM
        ProductFrequency
    GROUP BY
        customer_id
)
SELECT
    pf.customer_id,
    pf.product_id,
    p.product_name
FROM
    ProductFrequency pf
JOIN
    MaxFrequency mf ON pf.customer_id = mf.customer_id AND pf.order_count = mf.max_order_count
JOIN
    Products p ON pf.product_id = p.product_id
ORDER BY
    pf.customer_id, pf.product_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
