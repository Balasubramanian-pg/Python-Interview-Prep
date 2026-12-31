---
Difficulty: Hard
Date: 2025-07-29
---

# 1651. Hopper Company Queries III

## Problem Summary

We need to compute the average ride distance and average ride duration for every 3-month window from January to October 2020. Each window is calculated by summing the total ride distances and durations for the three months and dividing by 3. Results should be rounded to two decimal places and ordered by the starting month.

Let's build the solution incrementally:

### Step 1: Create a months table to ensure all months appear in our report

```SQL
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10
)
SELECT month FROM months;
```

Explanation: First, we create a Common Table Expression (CTE) that generates months 1-10, which will be our starting months for the 3-month windows. We stop at 10 because the last window is October-December.

### Step 2: Calculate ride metrics for each individual month in 2020

```SQL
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
)
SELECT * FROM monthly_metrics;
```

Explanation: This query calculates the total ride distance and duration for each month in 2020. We join the Rides and AcceptedRides tables, filter for rides in 2020, and then group by month.

### Step 3: Add missing months with zero values

```SQL
WITH months AS (
    SELECT 1 AS month
    UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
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
)
SELECT * FROM all_months_metrics ORDER BY month;
```

Explanation: Now we ensure all months are included in our results, even those with no rides. We use LEFT JOIN with the months CTE and COALESCE to set missing values to 0.

### Step 4: Calculate the 3-month rolling averages

```SQL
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

Explanation: This approach calculates the 3-month window averages by joining the all_months_metrics CTE three times - once for each month in the window. For each starting month, we add the metrics for that month and the next two months, then divide by 3. We round the results to 2 decimal places as required.

### Step 5: Simplify and optimize the query

```SQL
WITH monthly_metrics AS (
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
all_months AS (
    SELECT 1 AS month UNION SELECT 2 UNION SELECT 3 UNION SELECT 4
    UNION SELECT 5 UNION SELECT 6 UNION SELECT 7 UNION SELECT 8
    UNION SELECT 9 UNION SELECT 10 UNION SELECT 11 UNION SELECT 12
),
all_months_metrics AS (
    SELECT
        am.month,
        COALESCE(mm.total_distance, 0) AS total_distance,
        COALESCE(mm.total_duration, 0) AS total_duration
    FROM
        all_months am
    LEFT JOIN
        monthly_metrics mm ON am.month = mm.month
)
SELECT
    m1.month,
    ROUND((m1.total_distance + m2.total_distance + m3.total_distance) / 3, 2) AS average_ride_distance,
    ROUND((m1.total_duration + m2.total_duration + m3.total_duration) / 3, 2) AS average_ride_duration
FROM
    all_months_metrics m1
JOIN
    all_months_metrics m2 ON m2.month = m1.month + 1
JOIN
    all_months_metrics m3 ON m3.month = m1.month + 2
WHERE
    m1.month <= 10
ORDER BY
    m1.month;
```

Explanation: We've simplified the query by directly joining all_months_metrics with itself to create the 3-month window. We only include starting months up to 10 (since the last window is October-December). The calculations are the same but expressed more concisely.

## Solution

*Solution coming soon.*
