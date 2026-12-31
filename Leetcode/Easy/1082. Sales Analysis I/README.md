---
Difficulty: Easy
Date: 2025-07-29
---

# 1082. Sales Analysis I

## Finding the Best Seller by Total Sales Price

Let me solve this problem step by step while explaining my thought process.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT
    seller_id
FROM
    Sales
GROUP BY
    seller_id
HAVING
    SUM(price) = (
        SELECT
            MAX(total_sales)
        FROM (
            SELECT
                seller_id,
                SUM(price) AS total_sales
            FROM
                Sales
            GROUP BY
                seller_id
        ) AS seller_totals
    );
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
