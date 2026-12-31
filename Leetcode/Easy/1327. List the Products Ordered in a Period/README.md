---
Difficulty: Easy
Date: 2025-07-29
---

# 1327. List the Products Ordered in a Period

## Finding Products with At Least 100 Units Ordered in February 2020

To solve this problem, I need to identify products that had at least 100 units ordered during February 2020 and report their total units ordered. This requires:

1. Filtering orders from February 2020
2. Summing units by product
3. Filtering products with ≥100 units
4. Joining with Products table to get names

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT
    p.product_name,
    SUM(o.unit) AS unit
FROM
    Orders o
JOIN
    Products p ON o.product_id = p.product_id
WHERE
    o.order_date BETWEEN '2020-02-01' AND '2020-02-29'
GROUP BY
    p.product_id, p.product_name
HAVING
    SUM(o.unit) >= 100;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
