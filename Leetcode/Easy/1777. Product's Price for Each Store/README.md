---
Difficulty: Easy
Date: 2025-07-29
---

# 1777. Product's Price for Each Store

## Problem Summary

We need to transform the data from a row-based format (where each row has a product_id, store, and price) to a column-based format (where each row has a product_id and columns for each store's price).

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    product_id,
    MAX(CASE WHEN store = 'store1' THEN price END) AS store1,
    MAX(CASE WHEN store = 'store2' THEN price END) AS store2,
    MAX(CASE WHEN store = 'store3' THEN price END) AS store3
FROM
    Products
GROUP BY
    product_id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
