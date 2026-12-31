---
Difficulty: Hard
Date: 2025-07-29
---

# 3390. Longest Team Pass Streak

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.cn/problems/longest-team-pass-streak
**Description**

Table: `Teams`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH pass_details AS (
    SELECT
        p.pass_from,
        p.time_stamp,
        p.pass_to,
        t1.team_name AS from_team,
        t2.team_name AS to_team,
        CASE
            WHEN t1.team_name = t2.team_name THEN 1  -- Successful pass
            ELSE 0  -- Interception
        END AS is_successful
    FROM
        Passes p
    JOIN
        Teams t1 ON p.pass_from = t1.player_id
    JOIN
        Teams t2 ON p.pass_to = t2.player_id
    ORDER BY
        p.time_stamp
),
streak_groups AS (
    SELECT
        *,
        SUM(CASE WHEN is_successful = 0 THEN 1 ELSE 0 END) OVER (PARTITION BY from_team ORDER BY time_stamp) AS streak_group
    FROM
        pass_details
),
streak_lengths AS (
    SELECT
        from_team,
        streak_group,
        SUM(is_successful) AS streak_length
    FROM
        streak_groups
    GROUP BY
        from_team, streak_group
)
SELECT
    from_team AS team_name,
    MAX(streak_length) AS longest_streak
FROM
    streak_lengths
GROUP BY
    from_team
ORDER BY
    from_team
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
