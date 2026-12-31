---
Difficulty: Hard
Date: 2025-07-29
---

# 1635. Hopper Company Queries I

## Problem Summary

We need to generate a monthly report for 2020 showing:

1. The number of active drivers by the end of each month
2. The number of accepted rides in each month  
    The results should be ordered by month (1-12).  
    

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
),
active_drivers_by_month AS (
    SELECT
        m.month,
        COUNT(d.driver_id) AS active_drivers
    FROM
        months m
    LEFT JOIN
        Drivers d ON d.join_date <= CAST(CONCAT('2020-', m.month, '-01') AS DATE) + INTERVAL DAYOFMONTH(LAST_DAY(CONCAT('2020-', m.month, '-01'))) - 1 DAY
    GROUP BY
        m.month
),
accepted_rides_by_month AS (
    SELECT
        MONTH(r.requested_at) AS month,
        COUNT(ar.ride_id) AS accepted_rides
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
    COALESCE(d.active_drivers, 0) AS active_drivers,
    COALESCE(r.accepted_rides, 0) AS accepted_rides
FROM
    months m
LEFT JOIN
    active_drivers_by_month d ON m.month = d.month
LEFT JOIN
    accepted_rides_by_month r ON m.month = r.month
ORDER BY
    m.month;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
