---
Difficulty: Hard
Date: 2025-07-29
---

# 2991. Top Three Wineries

Status: Not started
Difficulty: Hard
Category: Join
Question Link: https://leetcode.com/problems/top-three-wineries
**Description**

Table: `Wineries`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH WineryTotalPoints AS (
    SELECT
        country,
        winery,
        SUM(points) AS total_points
    FROM Wineries
    GROUP BY country, winery
),
RankedWineries AS (
    SELECT
        country,
        winery,
        total_points,
        ROW_NUMBER() OVER(PARTITION BY country ORDER BY total_points DESC, winery ASC) as rnk
    FROM WineryTotalPoints
)
SELECT
    country,
    MAX(CASE WHEN rnk = 1 THEN CONCAT(winery, ' (', total_points, ')') END) AS top_winery,
    COALESCE(MAX(CASE WHEN rnk = 2 THEN CONCAT(winery, ' (', total_points, ')') END), 'No second winery') AS second_winery,
    COALESCE(MAX(CASE WHEN rnk = 3 THEN CONCAT(winery, ' (', total_points, ')') END), 'No third winery') AS third_winery
FROM RankedWineries
GROUP BY country
ORDER BY country ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
