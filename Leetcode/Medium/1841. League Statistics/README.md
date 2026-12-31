---
Difficulty: Medium
Date: 2025-07-29
---

# 1841. League Statistics

## Problem Understanding

This problem asks us to calculate football/soccer league statistics for each team, including:

1. Matches played
2. Points (3 for a win, 1 for a draw, 0 for a loss)
3. Goals for (scored by the team)
4. Goals against (scored against the team)
5. Goal difference (goals for - goals against)

We need to order the results by points (descending), then goal difference (descending), then team name (alphabetically).

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH home_stats AS (
    SELECT
        home_team_id AS team_id,
        COUNT(*) AS matches_played,
        SUM(CASE
            WHEN home_team_goals > away_team_goals THEN 3
            WHEN home_team_goals = away_team_goals THEN 1
            ELSE 0
        END) AS points,
        SUM(home_team_goals) AS goal_for,
        SUM(away_team_goals) AS goal_against
    FROM Matches
    GROUP BY home_team_id
),
away_stats AS (
    SELECT
        away_team_id AS team_id,
        COUNT(*) AS matches_played,
        SUM(CASE
            WHEN away_team_goals > home_team_goals THEN 3
            WHEN away_team_goals = home_team_goals THEN 1
            ELSE 0
        END) AS points,
        SUM(away_team_goals) AS goal_for,
        SUM(home_team_goals) AS goal_against
    FROM Matches
    GROUP BY away_team_id
),
combined_stats AS (
    SELECT
        team_id,
        SUM(matches_played) AS matches_played,
        SUM(points) AS points,
        SUM(goal_for) AS goal_for,
        SUM(goal_against) AS goal_against,
        SUM(goal_for) - SUM(goal_against) AS goal_diff
    FROM (
        SELECT * FROM home_stats
        UNION ALL
        SELECT * FROM away_stats
    ) AS all_stats
    GROUP BY team_id
)
SELECT
    t.team_name,
    c.matches_played,
    c.points,
    c.goal_for,
    c.goal_against,
    c.goal_diff
FROM combined_stats c
JOIN Teams t ON c.team_id = t.team_id
ORDER BY c.points DESC, c.goal_diff DESC, t.team_name ASC
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
