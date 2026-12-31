---
Difficulty: Hard
Date: 2025-07-29
---

# 1384. Total Sales Amount by Year

## Problem Analysis

We need to:

1. Match product IDs with product names
2. Break down sales periods into yearly components (2018-2020)
3. Calculate the total sales amount for each product in each year
4. Order results by product_id and report_year

## Key Challenge

The main complexity is handling sales periods that span across multiple years. For example, if a product is sold from December 2018 to January 2020, we need to split this into:

- Partial period in 2018 (Dec 1 - Dec 31)
- Full period in 2019 (Jan 1 - Dec 31)
- Partial period in 2020 (Jan 1 - Jan 1)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE YearTable AS (
    SELECT 2018 AS report_year
    UNION ALL
    SELECT report_year + 1
    FROM YearTable
    WHERE report_year < 2020
),
SalesPerYear AS (
    SELECT
        s.product_id,
        y.report_year,
        s.average_daily_sales,
        GREATEST(s.period_start, STR_TO_DATE(CONCAT(y.report_year, '-01-01'), '%Y-%m-%d')) AS start_date,
        LEAST(s.period_end, STR_TO_DATE(CONCAT(y.report_year, '-12-31'), '%Y-%m-%d')) AS end_date
    FROM
        Sales s
        JOIN YearTable y ON y.report_year BETWEEN YEAR(s.period_start) AND YEAR(s.period_end)
)
SELECT
    spy.product_id,
    p.product_name,
    spy.report_year,
    spy.average_daily_sales * (DATEDIFF(spy.end_date, spy.start_date) + 1) AS total_amount
FROM
    SalesPerYear spy
    JOIN Product p ON spy.product_id = p.product_id
ORDER BY
    spy.product_id,
    spy.report_year;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
