---
Difficulty: Hard
Date: 2025-07-29
---

# 2793. Status of Flight Tickets

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/status-of-flight-tickets
**Description**

Table: `Flights`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH PassengerFlightDetails AS (
    SELECT
        p.passenger_id,
        p.flight_id,
        p.booking_time,
        f.capacity
    FROM Passengers p
    JOIN Flights f ON p.flight_id = f.flight_id
)
SELECT
    passenger_id,
    flight_id, -- Keep for clarity, not in final output
    booking_time, -- Keep for clarity
    capacity, -- Keep for clarity
    -- Assign a rank to each passenger within their flight based on booking time
    ROW_NUMBER() OVER(PARTITION BY flight_id ORDER BY booking_time ASC) as booking_rank
FROM PassengerFlightDetails;
-- This calculates the booking rank for each passenger on their specific flight.
-- Rank 1 is the earliest booking, Rank 2 is the second earliest, etc.
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
