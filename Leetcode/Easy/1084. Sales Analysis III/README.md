---
Difficulty: Easy
Date: 2025-07-29
---

# 1084. Sales Analysis III

## Finding Products Sold Only in Q1 2019

To solve this problem, I need to identify products that were sold exclusively during the first quarter of 2019 (January 1 to March 31). This requires checking two conditions for each product:

1. It was sold during Q1 2019
2. It was not sold outside of Q1 2019

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT p.product_id, p.product_name
FROM Product p
WHERE p.product_id IN (
    -- Products sold in Q1 2019
    SELECT s.product_id
    FROM Sales s
    WHERE s.sale_date BETWEEN '2019-01-01' AND '2019-03-31'
)
AND p.product_id NOT IN (
    -- Products sold outside Q1 2019
    SELECT s.product_id
    FROM Sales s
    WHERE s.sale_date < '2019-01-01' OR s.sale_date > '2019-03-31'
);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
