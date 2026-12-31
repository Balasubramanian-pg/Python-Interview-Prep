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

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedBuses AS (
    SELECT
        bus_id,
        arrival_time,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS bus_rank
    FROM
        Buses
),
PassengerBusAssignment AS (
    SELECT
        p.passenger_id,
        MIN(b.bus_rank) AS bus_rank
    FROM
        Passengers p
    JOIN
        RankedBuses b ON p.arrival_time <= b.arrival_time
    GROUP BY
        p.passenger_id
)

SELECT
    b.bus_id,
    COUNT(pba.passenger_id) AS passengers_cnt
FROM
    RankedBuses b
LEFT JOIN
    PassengerBusAssignment pba ON b.bus_rank = pba.bus_rank
GROUP BY
    b.bus_id
ORDER BY
    b.bus_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
