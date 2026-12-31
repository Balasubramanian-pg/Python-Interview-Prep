---
Difficulty: Medium
Date: 2025-07-29
---

# 3252. Premier League Table Ranking II

Status: Not started
Difficulty: Intermediate
Pattern Group: Sports Analytics
Category: Rank
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/premier-league-table-ranking-ii
**Description**

Table: `TeamStats`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH PointsRank AS (
    SELECT
        team_id,
        team_name,
        (wins * 3) + (draws * 1) + (losses * 0) AS points,
        RANK() OVER (ORDER BY (wins * 3) + (draws * 1) + (losses * 0) DESC) AS position
    FROM
        TeamStats
),
TierAssign AS (
    SELECT
        team_name,
        points,
        position,
        NTILE(3) OVER (ORDER BY points DESC) AS tier_num
    FROM
        PointsRank
)
SELECT
    team_name,
    points,
    position,
    CASE tier_num
        WHEN 1 THEN 'Tier 1'
        WHEN 2 THEN 'Tier 2'
        WHEN 3 THEN 'Tier 3'
    END AS tier
FROM
    TierAssign
ORDER BY
    points DESC, team_name ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
