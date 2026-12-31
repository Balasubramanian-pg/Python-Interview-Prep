---
Difficulty: Hard
Date: 2025-07-29
---

# 3214. Year on Year Growth Rate

Status: Not started
Difficulty: Hard
Question Link: https://leetcode.com/problems/year-on-year-growth-rate
**Description**

Table: `user_transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH YearlySpend AS (
    SELECT
        YEAR(transaction_date) AS year,
        product_id,
        SUM(spend) AS curr_year_spend
    FROM
        user_transactions
    GROUP BY
        YEAR(transaction_date), product_id
),
YearlySpendWithPrev AS (
    SELECT
        ys1.year,
        ys1.product_id,
        ys1.curr_year_spend,
        ys2.curr_year_spend AS prev_year_spend
    FROM
        YearlySpend ys1
    LEFT JOIN
        YearlySpend ys2
    ON
        ys1.product_id = ys2.product_id
        AND ys1.year = ys2.year + 1
)
SELECT
    year,
    product_id,
    curr_year_spend,
    prev_year_spend,
    ROUND(
        CASE
            WHEN prev_year_spend IS NOT NULL AND prev_year_spend != 0
            THEN ((curr_year_spend - prev_year_spend) / prev_year_spend) * 100
            ELSE NULL
        END,
        2
    ) AS yoy_rate
FROM
    YearlySpendWithPrev
ORDER BY
    product_id, year;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
