---
Difficulty: Easy
Date: 2025-07-29
---

# 1543. Fix Product Name Format

Status: Not started
Difficulty: Easy
Category: CTE
Sub Category:
  - Group BY
  - Order BY
Question Link: https://leetcode.com/problems/fix-product-name-format
**Description**

Table: `Sales`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH
    CleanedSales AS (
        SELECT
            LOWER(TRIM(product_name)) AS product_name,
            DATE_FORMAT(sale_date, '%Y-%m') AS sale_date
        FROM Sales
    )
SELECT
    product_name,
    sale_date,
    COUNT(*) AS total
FROM CleanedSales
GROUP BY product_name, sale_date
ORDER BY product_name, sale_date;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
