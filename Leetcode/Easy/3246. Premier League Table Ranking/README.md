---
Difficulty: Easy
Date: 2025-07-29
---

# 3246. Premier League Table Ranking

Status: Not started
Difficulty: Easy
Pattern Group: Sports Analytics
Category: Rank
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/premier-league-table-ranking
**Description**

Table: `TeamStats`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH PointsCalc AS (
    SELECT
        team_id,
        team_name,
        (wins * 3) + (draws * 1) + (losses * 0) AS points
    FROM
        TeamStats
),
RankedTeams AS (
    SELECT
        team_id,
        team_name,
        points,
        RANK() OVER (ORDER BY points DESC) AS position
    FROM
        PointsCalc
)
SELECT
    team_id,
    team_name,
    points,
    position
FROM
    RankedTeams
ORDER BY
    points DESC, team_name ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
