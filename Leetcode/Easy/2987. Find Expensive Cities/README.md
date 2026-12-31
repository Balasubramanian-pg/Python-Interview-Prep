---
Difficulty: Easy
Date: 2025-07-29
---

# 2987. Find Expensive Cities

Status: Not started
Difficulty: Easy
Category: CTE
Sub Category:
  - SubQuery
Question Link: https://leetcode.com/problems/find-expensive-cities
**Description**

Table: `Listings`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH CityAverages AS (
    SELECT
        city,
        AVG(price) AS city_average_price
    FROM Listings
    GROUP BY city
),
NationalAverage AS (
    SELECT
        AVG(price) AS national_average_price
    FROM Listings
)
SELECT
    ca.city
FROM CityAverages ca
-- Compare each city's average to the national average
WHERE ca.city_average_price > (SELECT national_average_price FROM NationalAverage);
-- This combines the city averages and the national average, and filters to keep only cities where the city average is higher.
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
