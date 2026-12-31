---
Difficulty: Medium
Date: 2025-07-29
---

# 3293. Calculate Product Final Price

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/calculate-product-final-price
**Description**

Table: `Products`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    p.product_id,
    CASE
        WHEN d.discount IS NOT NULL THEN ROUND(p.price * (1 - d.discount / 100), 2)
        ELSE p.price
    END AS final_price,
    p.category
FROM
    Products p
LEFT JOIN
    Discounts d ON p.category = d.category
ORDER BY
    p.product_id ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
