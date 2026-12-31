---
Difficulty: Hard
Date: 2025-07-29
---

# 2153. The Number of Passengers in Each Bus II

## Problem Understanding

In plain English, we need to:

1. Determine how many passengers each bus picks up, considering bus capacity
2. A passenger can use a bus if they arrived at or before the bus
3. A passenger can only use the earliest available bus after they arrive
4. If more passengers are waiting than the bus capacity, only the earliest arriving passengers (up to capacity) will get on
5. Return the count of passengers per bus, sorted by bus_id

This is more complex than the previous problem because we need to handle bus capacity limits.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH PassengerQueue AS (
    -- Track which passengers are waiting and for which bus
    SELECT
        p.passenger_id,
        p.arrival_time,
        MIN(b.bus_id) AS first_available_bus,
        ROW_NUMBER() OVER (ORDER BY p.arrival_time, p.passenger_id) AS queue_position
    FROM
        Passengers p
    JOIN
        Buses b ON p.arrival_time <= b.arrival_time
    GROUP BY
        p.passenger_id, p.arrival_time
),
BusPassengers AS (
    -- For each bus, determine which passengers can board based on capacity
    SELECT
        b.bus_id,
        b.arrival_time,
        b.capacity,
        pq.passenger_id,
        pq.queue_position,
        ROW_NUMBER() OVER (
            PARTITION BY b.bus_id
            ORDER BY pq.arrival_time, pq.passenger_id
        ) AS boarding_order
    FROM
        Buses b
    JOIN
        PassengerQueue pq ON b.bus_id = pq.first_available_bus
    WHERE
        NOT EXISTS (
            SELECT 1
            FROM PassengerQueue pq2
            JOIN Buses b2 ON pq2.first_available_bus = b2.bus_id
            WHERE pq2.passenger_id = pq.passenger_id
            AND b2.arrival_time < b.arrival_time
        )
),
BoardedPassengers AS (
    -- Only include passengers who can board (within capacity)
    SELECT
        bus_id,
        passenger_id
    FROM
        BusPassengers
    WHERE
        boarding_order <= capacity
)

-- Count passengers per bus
SELECT
    b.bus_id,
    COUNT(bp.passenger_id) AS passengers_cnt
FROM
    Buses b
LEFT JOIN
    BoardedPassengers bp ON b.bus_id = bp.bus_id
GROUP BY
    b.bus_id
ORDER BY
    b.bus_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
