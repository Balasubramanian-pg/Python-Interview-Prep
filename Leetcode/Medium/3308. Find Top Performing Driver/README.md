---
Difficulty: Medium
Date: 2025-07-29
---

# 3308. Find Top Performing Driver

Status: Not started
Difficulty: Intermediate
Pattern Group: Top N
Category: Join
Sub Category:
  - Window Function
Question Link: https://leetcode.com/problems/find-top-performing-driver
**Description**

Table: `Drivers`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH driver_metrics AS (
    SELECT 
        v.fuel_type,
        d.driver_id,
        ROUND(AVG(t.rating), 2) AS rating,
        SUM(t.distance) AS distance,
        d.accidents
    FROM 
        Vehicles v
    JOIN 
        Trips t ON v.vehicle_id = t.vehicle_id
    JOIN 
        Drivers d ON v.driver_id = d.driver_id
    GROUP BY 
        v.fuel_type, d.driver_id
),
ranked_drivers AS (
    SELECT 
        fuel_type,
        driver_id,
        rating,
        distance,
        RANK() OVER (
            PARTITION BY fuel_type 
            ORDER BY rating DESC, distance DESC, accidents ASC
        ) AS driver_rank
    FROM 
        driver_metrics
)
SELECT 
    fuel_type,
    driver_id,
    rating,
    distance
FROM 
    ranked_drivers
WHERE 
    driver_rank = 1
ORDER BY 
    fuel_type ASC;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
