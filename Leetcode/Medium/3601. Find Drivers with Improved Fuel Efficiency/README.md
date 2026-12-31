---
Difficulty: Medium
Date: 2025-07-29
---

# 3601. Find Drivers with Improved Fuel Efficiency

## Problem

Find drivers whose average fuel efficiency (`distance_km / fuel_consumed`) improved from the **first half of the year (Jan–Jun)** to the **second half (Jul–Dec)**. Include only drivers who have trips in **both** halves, and round all numeric outputs to **2 decimal places**.

**Tables:**

- **`drivers`**: `driver_id` (`int`, PK), `driver_name` (`varchar`)
- **`trips`**: `trip_id` (`int`, PK), `driver_id` (`int`), `trip_date` (`date`), `distance_km` (`decimal`), `fuel_consumed` (`decimal`)

**Output:**
Return `driver_id`, `driver_name`, `first_half_avg`, `second_half_avg`, and `efficiency_improvement` (`second_half_avg - first_half_avg`), ordered by `efficiency_improvement DESC`, `driver_name ASC`.

## Solution

### Approach

Aggregate per-trip fuel efficiency (`distance_km / fuel_consumed`) conditionally for Jan–Jun and Jul–Dec, filter to drivers present in both halves with improvement > 0, and round to 2 decimals.

### Reference SQL Solution

```sql
WITH HalfStats AS (
    SELECT
        driver_id,
        AVG(CASE WHEN MONTH(trip_date) <= 6 THEN distance_km / fuel_consumed END) AS first_half_avg,
        AVG(CASE WHEN MONTH(trip_date) >= 7 THEN distance_km / fuel_consumed END) AS second_half_avg
    FROM trips
    GROUP BY driver_id
)
SELECT
    d.driver_id,
    d.driver_name,
    ROUND(h.first_half_avg, 2) AS first_half_avg,
    ROUND(h.second_half_avg, 2) AS second_half_avg,
    ROUND(h.second_half_avg - h.first_half_avg, 2) AS efficiency_improvement
FROM HalfStats h
JOIN drivers d
  ON h.driver_id = d.driver_id
WHERE h.first_half_avg IS NOT NULL
  AND h.second_half_avg IS NOT NULL
  AND h.second_half_avg > h.first_half_avg
ORDER BY efficiency_improvement DESC, d.driver_name ASC;
```

### Edge Cases & Review Notes

- Compute `efficiency_improvement` from unrounded averages, then round to 2 decimal places.
- Exclude drivers who only drove in one half of the year.
