---
Difficulty: Hard
Date: 2025-07-29
---

# 3384. Team Dominance by Pass Success

Status: Not started
Difficulty: Hard
Pattern Group: Sports Analytics
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/team-dominance-by-pass-success
**Description**

Table: `Teams`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- Generate all team and half combinations
WITH team_halves AS (
    SELECT
        t.team_name,
        h.half_number
    FROM
        (SELECT DISTINCT team_name FROM Teams) t
    CROSS JOIN
        (SELECT 1 AS half_number UNION SELECT 2) h
),
-- Calculate dominance scores
dominance_scores AS (
    SELECT
        t1.team_name,
        CASE
            WHEN p.time_stamp <= '45:00' THEN 1  -- First half
            ELSE 2  -- Second half
        END AS half_number,
        SUM(
            CASE
                WHEN t1.team_name = t2.team_name THEN 1  -- Successful pass
                ELSE -1  -- Interception
            END
        ) AS dominance
    FROM
        Passes p
    JOIN
        Teams t1 ON p.pass_from = t1.player_id
    JOIN
        Teams t2 ON p.pass_to = t2.player_id
    GROUP BY
        t1.team_name,
        CASE
            WHEN p.time_stamp <= '45:00' THEN 1  -- First half
            ELSE 2  -- Second half
        END
)
-- Join team_halves with dominance_scores
SELECT
    th.team_name,
    th.half_number,
    COALESCE(ds.dominance, 0) AS dominance
FROM
    team_halves th
LEFT JOIN
    dominance_scores ds ON th.team_name = ds.team_name AND th.half_number = ds.half_number
ORDER BY
    th.team_name ASC,
    th.half_number ASC
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
