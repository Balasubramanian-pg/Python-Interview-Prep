---
Difficulty: Medium
Date: 2025-07-29
---

# 2783. Flight Occupancy and Waitlist Analysis

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/flight-occupancy-and-waitlist-analysis
**Description**

Table: `Flights`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH PassengerCounts AS (
    SELECT
        flight_id,
        COUNT(passenger_id) AS total_passengers
    FROM Passengers
    GROUP BY flight_id
)
SELECT
    f.flight_id,
    f.capacity, -- Not needed in final output, but helpful for understanding
    pc.total_passengers, -- Not needed in final output
    LEAST(f.capacity, COALESCE(pc.total_passengers, 0)) AS booked_cnt,
    -- Waitlisted passengers is total passengers minus booked passengers, minimum 0
    GREATEST(0, COALESCE(pc.total_passengers, 0) - LEAST(f.capacity, COALESCE(pc.total_passengers, 0))) AS waitlist_cnt
    -- A simpler way: GREATEST(0, total_passengers - capacity)
FROM Flights f
LEFT JOIN PassengerCounts pc ON f.flight_id = pc.flight_id;
-- This adds the calculated number of waitlisted passengers.
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
