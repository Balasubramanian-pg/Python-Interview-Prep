---
Difficulty: Hard
Date: 2025-07-29
---

# 1651. Hopper Company Queries III

## Problem Summary

We need to compute the average ride distance and average ride duration for every 3-month window from January to October 2020. Each window is calculated by summing the total ride distances and durations for the three months and dividing by 3. Results should be rounded to two decimal places and ordered by the starting month.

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
    UNION SELECT 9 UNION SELECT 10
),
monthly_metrics AS (
    SELECT
        MONTH(r.requested_at) AS month,
        SUM(ar.ride_distance) AS total_distance,
        SUM(ar.ride_duration) AS total_duration
    FROM
        Rides r
    INNER JOIN
        AcceptedRides ar ON r.ride_id = ar.ride_id
    WHERE
        YEAR(r.requested_at) = 2020
    GROUP BY
        MONTH(r.requested_at)
),
all_months_metrics AS (
    SELECT
        m.month,
        COALESCE(mm.total_distance, 0) AS total_distance,
        COALESCE(mm.total_duration, 0) AS total_duration
    FROM
        months m
    LEFT JOIN
        monthly_metrics mm ON m.month = mm.month
    ORDER BY
        m.month
),
window_metrics AS (
    SELECT
        start_month.month,
        (
            COALESCE(m1.total_distance, 0) +
            COALESCE(m2.total_distance, 0) +
            COALESCE(m3.total_distance, 0)
        ) / 3 AS average_ride_distance,
        (
            COALESCE(m1.total_duration, 0) +
            COALESCE(m2.total_duration, 0) +
            COALESCE(m3.total_duration, 0)
        ) / 3 AS average_ride_duration
    FROM
        months start_month
    LEFT JOIN
        all_months_metrics m1 ON m1.month = start_month.month
    LEFT JOIN
        all_months_metrics m2 ON m2.month = start_month.month + 1
    LEFT JOIN
        all_months_metrics m3 ON m3.month = start_month.month + 2
)
SELECT
    month,
    ROUND(average_ride_distance, 2) AS average_ride_distance,
    ROUND(average_ride_duration, 2) AS average_ride_duration
FROM
    window_metrics
ORDER BY
    month;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
