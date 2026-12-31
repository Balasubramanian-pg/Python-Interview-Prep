---
Difficulty: Hard
Date: 2025-07-29
---

# 2474. Customers With Strictly Increasing Purchases

Status: Not started
Difficulty: Easy
Category: CTE
Question Link: https://leetcode.com/problems/customers-with-strictly-increasing-purchases
**Description**

Table: `Orders`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH customer_years AS (
    SELECT
        customer_id,
        MIN(YEAR(order_date)) as first_year,
        MAX(YEAR(order_date)) as last_year
    FROM Orders
    GROUP BY customer_id
),
yearly_totals AS (
    SELECT
        customer_id,
        YEAR(order_date) as year,
        SUM(price) as total_price
    FROM Orders
    GROUP BY customer_id, YEAR(order_date)
),
all_years AS (
    SELECT
        cy.customer_id,
        year
    FROM customer_years cy
    JOIN (
        SELECT DISTINCT y.year
        FROM (
            SELECT MIN(YEAR(order_date)) as min_year, MAX(YEAR(order_date)) as max_year
            FROM Orders
        ) yr
        CROSS JOIN (
            SELECT YEAR(order_date) as year FROM Orders
            UNION
            SELECT YEAR(order_date) + 1 FROM Orders
            UNION
            SELECT YEAR(order_date) - 1 FROM Orders
        ) y
        WHERE y.year BETWEEN yr.min_year AND yr.max_year
    ) years ON years.year BETWEEN cy.first_year AND cy.last_year
),
complete_yearly_totals AS (
    SELECT
        ay.customer_id,
        ay.year,
        COALESCE(yt.total_price, 0) as total_price
    FROM all_years ay
    LEFT JOIN yearly_totals yt ON ay.customer_id = yt.customer_id AND ay.year = yt.year
),
yearly_check AS (
    SELECT
        t1.customer_id,
        t1.year,
        t1.total_price,
        t2.year as next_year,
        t2.total_price as next_total_price,
        CASE WHEN t2.total_price > t1.total_price THEN 1 ELSE 0 END as is_increasing
    FROM complete_yearly_totals t1
    JOIN complete_yearly_totals t2 ON t1.customer_id = t2.customer_id AND t2.year = t1.year + 1
)
SELECT
    customer_id
FROM (
    SELECT
        customer_id,
        MIN(is_increasing) as all_increasing
    FROM yearly_check
    GROUP BY customer_id
) check_results
WHERE all_increasing = 1
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
