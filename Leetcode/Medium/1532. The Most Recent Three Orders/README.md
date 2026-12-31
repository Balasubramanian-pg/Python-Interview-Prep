---
Difficulty: Medium
Date: 2025-07-29
---

# 1532. The Most Recent Three Orders

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
  - Order BY
  - WHERE
Question Link: https://leetcode.com/problems/the-most-recent-three-orders
**Description**

Table: `Customers`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RecentOrders AS (
    SELECT
        c.name AS customer_name,
        o.customer_id,
        o.order_id,
        o.order_date,
        ROW_NUMBER() OVER(PARTITION BY o.customer_id ORDER BY o.order_date DESC) AS order_rank
    FROM Orders o
    JOIN Customers c ON o.customer_id = c.customer_id
)
SELECT
    customer_name,
    customer_id,
    order_id,
    order_date
FROM RecentOrders
WHERE order_rank <= n  -- This would be a parameter
ORDER BY customer_name ASC, customer_id ASC, order_date DESC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
