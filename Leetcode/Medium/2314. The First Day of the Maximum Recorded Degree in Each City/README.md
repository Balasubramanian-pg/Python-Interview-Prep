---
Difficulty: Medium
Date: 2025-07-29
---

# 2314. The First Day of the Maximum Recorded Degree in Each City

Status: Not started
Difficulty: Intermediate
Category: Rank
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/the-first-day-of-the-maximum-recorded-degree-in-each-city
**Description**

Table: `Weather`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH MaxTemps AS (
    SELECT city_id, MAX(degree) as max_degree
    FROM Weather
    GROUP BY city_id
),
RankedDays AS (
    SELECT
        w.city_id,
        w.day,
        w.degree,
        ROW_NUMBER() OVER (PARTITION BY w.city_id ORDER BY w.day) as row_num
    FROM Weather w
    JOIN MaxTemps m ON w.city_id = m.city_id AND w.degree = m.max_degree
)
SELECT city_id, day, degree
FROM RankedDays
WHERE row_num = 1
ORDER BY city_id
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
