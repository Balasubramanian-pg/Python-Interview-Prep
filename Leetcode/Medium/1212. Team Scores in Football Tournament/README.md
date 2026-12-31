---
Difficulty: Medium
Date: 2025-07-29
---

# 1212. Team Scores in Football Tournament

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/team-scores-in-football-tournament
**Description**

Table: `Teams`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    t.team_id,
    t.team_name,
    COALESCE(SUM(p.points), 0) AS num_points
FROM Teams t
LEFT JOIN (
    SELECT team_id, points
    FROM (
        SELECT host_team AS team_id,
            CASE
                WHEN host_goals > guest_goals THEN 3
                WHEN host_goals = guest_goals THEN 1
                ELSE 0
            END AS points
        FROM Matches
        UNION ALL
        SELECT guest_team AS team_id,
            CASE
                WHEN guest_goals > host_goals THEN 3
                WHEN guest_goals = host_goals THEN 1
                ELSE 0
            END AS points
        FROM Matches
    ) AS match_points
) AS p ON t.team_id = p.team_id
GROUP BY t.team_id, t.team_name
ORDER BY num_points DESC, t.team_id ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
