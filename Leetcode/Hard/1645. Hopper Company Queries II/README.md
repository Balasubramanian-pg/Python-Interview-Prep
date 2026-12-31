---
Difficulty: Hard
Date: 2025-07-29
---

# 1645. Hopper Company Queries II

## Problem Summary

We need to calculate the percentage of working drivers for each month of 2020, where:

- A working driver is one who has at least one accepted ride during that month
- The percentage is calculated as (number of working drivers / number of available drivers) * 100
- Available drivers are those who joined by the end of that month
- If there are no available drivers, the percentage is 0
- Results should be rounded to 2 decimal places and ordered by month

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
),
available_drivers AS (
    SELECT
        m.month,
        COUNT(d.driver_id) AS available_count
    FROM
        months m
    LEFT JOIN
        Drivers d ON d.join_date <= LAST_DAY(CONCAT('2020-', m.month, '-01'))
    GROUP BY
        m.month
),
working_drivers AS (
    SELECT
        MONTH(r.requested_at) AS month,
        COUNT(DISTINCT ar.driver_id) AS working_count
    FROM
        Rides r
    INNER JOIN
        AcceptedRides ar ON r.ride_id = ar.ride_id
    WHERE
        YEAR(r.requested_at) = 2020
    GROUP BY
        MONTH(r.requested_at)
)
SELECT
    m.month,
    ROUND(
        CASE
            WHEN COALESCE(ad.available_count, 0) = 0 THEN 0
            ELSE (COALESCE(wd.working_count, 0) / ad.available_count) * 100
        END,
    2) AS working_percentage
FROM
    months m
LEFT JOIN
    available_drivers ad ON m.month = ad.month
LEFT JOIN
    working_drivers wd ON m.month = wd.month
ORDER BY
    m.month;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
