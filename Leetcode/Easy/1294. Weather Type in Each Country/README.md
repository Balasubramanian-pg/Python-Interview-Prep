---
Difficulty: Easy
Date: 2025-07-29
---

# 1294. Weather Type in Each Country

## Problem Understanding

We need to:

1. Find the average weather state for each country specifically for November 2019
2. Classify each country's average weather as:
    - Cold: average ≤ 15
    - Hot: average ≥ 25
    - Warm: 15 < average < 25
3. Join with the Countries table to show country names in the result

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
WITH NovemberWeather AS (
    SELECT country_id, weather_state
    FROM Weather
    WHERE day BETWEEN '2019-11-01' AND '2019-11-30'
)
SELECT
    c.country_name,
    CASE
        WHEN AVG(w.weather_state) <= 15 THEN 'Cold'
        WHEN AVG(w.weather_state) >= 25 THEN 'Hot'
        ELSE 'Warm'
    END AS weather_type
FROM Countries c
JOIN NovemberWeather w ON c.country_id = w.country_id
GROUP BY c.country_id, c.country_name;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
