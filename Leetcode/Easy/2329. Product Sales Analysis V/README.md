---
Difficulty: Easy
Date: 2025-07-29
---

# 2329. Product Sales Analysis V

Status: Not started
Difficulty: Easy
Category: Join
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/product-sales-analysis-v
**Description**

Table: `Sales`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    s.user_id,
    SUM(s.quantity * p.price) as spending
FROM Sales s
JOIN Product p ON s.product_id = p.product_id
GROUP BY s.user_id
ORDER BY spending DESC, s.user_id ASC
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
