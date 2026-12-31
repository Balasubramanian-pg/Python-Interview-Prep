---
Difficulty: Medium
Date: 2025-07-29
---

# 2984. Find Peak Calling Hours for Each City

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Window Function
Question Link: https://leetcode.com/problems/find-peak-calling-hours-for-each-city
**Description**

Table: `Calls`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH HourlyCallCounts AS (
    SELECT
        city,
        EXTRACT(HOUR FROM call_time) AS call_hour,
        COUNT(*) AS number_of_calls
    FROM Calls
    GROUP BY city, EXTRACT(HOUR FROM call_time)
),
RankedHourlyCounts AS (
    SELECT
        city,
        call_hour,
        number_of_calls,
        DENSE_RANK() OVER (PARTITION BY city ORDER BY number_of_calls DESC) as rnk
    FROM HourlyCallCounts
)
SELECT
    city,
    call_hour AS peak_calling_hour,
    number_of_calls
FROM RankedHourlyCounts
WHERE rnk = 1
ORDER BY peak_calling_hour DESC, city DESC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
