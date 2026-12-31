---
Difficulty: Medium
Date: 2025-07-29
---

# 2142. The Number of Passengers in Each Bus I

## Problem Understanding

In plain English, we need to:

1. Determine how many passengers each bus picks up
2. A passenger can use a bus if they arrived at the station before or at the same time as the bus
3. A passenger can only use the first available bus after they arrive
4. Return the count of passengers per bus, sorted by bus_id

Let's build the solution incrementally:

## Step 1: Identify which bus each passenger uses

First, we need to determine which bus each passenger will take. A passenger will take the earliest bus that arrives at or after their arrival time.

```SQL
SELECT
    p.passenger_id,
    MIN(b.bus_id) AS bus_id
FROM
    Passengers p,
    Buses b
WHERE
    p.arrival_time <= b.arrival_time
GROUP BY
    p.passenger_id;
```

Explanation: This query joins passengers with buses where the passenger arrives before or at the same time as the bus. We use MIN(bus_id) to get the earliest bus (assuming bus_id correlates with arrival time), and GROUP BY passenger_id to ensure each passenger is assigned to exactly one bus.

## Step 2: Count passengers per bus

Now, we can count how many passengers use each bus.

```SQL
SELECT
    b.bus_id,
    COUNT(p.passenger_id) AS passengers_cnt
FROM
    Buses b
LEFT JOIN (
    SELECT
        p.passenger_id,
        MIN(b.bus_id) AS bus_id
    FROM
        Passengers p,
        Buses b
    WHERE
        p.arrival_time <= b.arrival_time
    GROUP BY
        p.passenger_id
) AS passenger_buses ON b.bus_id = passenger_buses.bus_id
GROUP BY
    b.bus_id
ORDER BY
    b.bus_id;
```

Explanation: We use the previous query as a subquery to match passengers to their buses. Then we LEFT JOIN this with the Buses table to ensure all buses are included, even those with no passengers. Finally, we count passengers per bus and order by bus_id.

## Step 3: Refine the solution to handle the issue of arrival time

There's a subtle issue in the previous approach. We're using MIN(bus_id) to get the earliest bus, but we should really be using the bus with the minimum arrival_time. Let's correct that:

```SQL
WITH PassengerBuses AS (
    SELECT
        p.passenger_id,
        FIRST_VALUE(b.bus_id) OVER (
            PARTITION BY p.passenger_id
            ORDER BY b.arrival_time, b.bus_id
            ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
        ) AS bus_id
    FROM
        Passengers p
    JOIN
        Buses b ON p.arrival_time <= b.arrival_time
)

SELECT
    b.bus_id,
    COUNT(pb.passenger_id) AS passengers_cnt
FROM
    Buses b
LEFT JOIN
    PassengerBuses pb ON b.bus_id = pb.bus_id
GROUP BY
    b.bus_id
ORDER BY
    b.bus_id;
```

Explanation: We use a window function to get the earliest bus for each passenger, then count as before.

## Solution

*Solution coming soon.*
