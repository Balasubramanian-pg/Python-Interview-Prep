---
Difficulty: Easy
Date: 2025-07-29
---

# 607. Sales Person

## Finding Salespersons Without Orders Related to "RED" Company

To solve this problem, I need to identify salespersons who have never made any sales to the company named "RED". This requires checking the orders table to see which salespersons are associated with "RED" company orders and then excluding them from our results.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT s.name
FROM SalesPerson s
WHERE s.sales_id NOT IN (
    SELECT DISTINCT o.sales_id
    FROM Orders o
    JOIN Company c ON o.com_id = c.com_id
    WHERE c.name = 'RED'
);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
