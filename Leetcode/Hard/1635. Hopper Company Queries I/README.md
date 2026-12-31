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

### Step 1: Create a months table to ensure all months of 2020 appear in our report

```SQL
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
)
SELECT month FROM months;
```

Explanation: First, we create a Common Table Expression (CTE) that generates all 12 months. This ensures our final result includes all months of 2020, even if there are no drivers or rides in some months.

### Step 2: Count active drivers by the end of each month

```SQL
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
        Drivers d ON YEAR(d.join_date) <= 2020
        AND MONTH(d.join_date) <= m.month
        AND (YEAR(d.join_date) < 2020 OR MONTH(d.join_date) <= m.month)
    GROUP BY
        m.month
)
SELECT * FROM active_drivers_by_month;
```

Explanation: Here we join our months CTE with the Drivers table, but we only include drivers who joined by the end of each month in 2020 or earlier. The conditions ensure we count drivers who joined before 2020 as well as those who joined during 2020 up to the current month.

### Step 3: Simplify and correct the active drivers count

```SQL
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
        Drivers d ON d.join_date <= CONCAT('2020-', m.month, '-31')
    GROUP BY
        m.month
)
SELECT * FROM active_drivers_by_month;
```

Explanation: We simplified the join condition to count all drivers who joined on or before the last day of each month in 2020. We're using string concatenation to create a date for comparison.

### Step 4: Count accepted rides for each month in 2020

```SQL
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
),
rides_by_month AS (
    SELECT
        MONTH(r.requested_at) AS month,
        COUNT(ar.ride_id) AS accepted_rides
    FROM
        Rides r
    LEFT JOIN
        AcceptedRides ar ON r.ride_id = ar.ride_id
    WHERE
        YEAR(r.requested_at) = 2020
    GROUP BY
        MONTH(r.requested_at)
)
SELECT
    m.month,
    COALESCE(r.accepted_rides, 0) AS accepted_rides
FROM
    months m
LEFT JOIN
    rides_by_month r ON m.month = r.month;
```

Explanation: Now we're counting accepted rides for each month in 2020. We join the Rides and AcceptedRides tables, filter for 2020 requests, and group by month. The LEFT JOIN with COALESCE ensures we show 0 for months with no accepted rides.

### Step 5: Combine both queries to create the final solution

```SQL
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

Explanation: This query combines both parts. We create two CTEs - one for active drivers and one for accepted rides. Then we join them with our months CTE to produce the final report with both metrics for each month, ordered by month.

## Solution

*Solution coming soon.*
