---
Difficulty: Easy
Date: 2025-07-29
---

# 1677. Product's Worth Over Invoices

## Problem Summary

We need to calculate the total amount due (rest), paid, canceled, and refunded for each product across all invoices, and return the results ordered by product name.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    p.name,
    COALESCE(SUM(i.rest), 0) AS rest,
    COALESCE(SUM(i.paid), 0) AS paid,
    COALESCE(SUM(i.canceled), 0) AS canceled,
    COALESCE(SUM(i.refunded), 0) AS refunded
FROM
    Product p
LEFT JOIN
    Invoice i ON p.product_id = i.product_id
GROUP BY
    p.name
ORDER BY
    p.name;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
