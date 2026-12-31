---
Difficulty: Medium
Date: 2025-07-29
---

# 2238. Number of Times a Driver Was a Passenger

## Problem Understanding

This problem asks us to find each driver and count how many times they were a passenger in other rides. We need to:

1. Identify all unique drivers
2. Count how many times each driver appears as a passenger
3. Return each driver with their passenger count

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT DISTINCT r1.driver_id,
       COUNT(r2.ride_id) AS cnt
FROM Rides r1
LEFT JOIN Rides r2 ON r1.driver_id = r2.passenger_id
GROUP BY r1.driver_id
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
