---
Difficulty: Medium
Date: 2025-07-29
---

# 3322. Premier League Table Ranking III

Status: Not started
Difficulty: Intermediate
Category: Rank
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/premier-league-table-ranking-iii
**Description**

Table: `SeasonStats`

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    season_id,
    team_id,
    team_name,
    (wins * 3) + (draws * 1) AS points,
    (goals_for - goals_against) AS goal_difference,
    RANK() OVER (
        PARTITION BY season_id
        ORDER BY (wins * 3) + (draws * 1) DESC,
               (goals_for - goals_against) DESC,
               team_name ASC
    ) AS position
FROM
    SeasonStats
ORDER BY
    season_id ASC,
    position ASC,
    team_name ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
