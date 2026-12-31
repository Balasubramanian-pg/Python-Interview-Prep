---
Difficulty: Easy
Date: 2025-07-29
---

# 1068. Product Sales Analysis I

Status: Not started
Difficulty: Easy
Question Link: https://leetcode.com/problems/product-sales-analysis-i/
Table: `Sales`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT
    Product.product_name,
    Sales.year,
    Sales.price
FROM Sales
JOIN Product ON Sales.product_id = Product.product_id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
