---
Difficulty: Medium
Date: 2025-07-29
---

# 2324. Product Sales Analysis IV

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/product-sales-analysis-iv
**Description**

Table: `Sales`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH UserProductSpend AS (
    SELECT
        s.user_id,
        s.product_id,
        SUM(s.quantity * p.price) as total_spent
    FROM Sales s
    JOIN Product p ON s.product_id = p.product_id
    GROUP BY s.user_id, s.product_id
),
UserMaxSpend AS (
    SELECT
        user_id,
        MAX(total_spent) as max_spent
    FROM UserProductSpend
    GROUP BY user_id
)
SELECT
    ups.user_id,
    ups.product_id
FROM UserProductSpend ups
JOIN UserMaxSpend ums ON ups.user_id = ums.user_id AND ups.total_spent = ums.max_spent
ORDER BY ups.user_id
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
