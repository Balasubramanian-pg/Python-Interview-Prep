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

## Step 1: Identify team appearances in matches

```SQL
SELECT team_id
FROM (
    SELECT home_team_id AS team_id FROM Matches
    UNION ALL
    SELECT away_team_id AS team_id FROM Matches
) AS all_teams
```

Explanation: First, we need to gather all team appearances in matches. We use UNION ALL to combine home teams and away teams into a single column.

## Step 2: Count matches played by each team

```SQL
SELECT
    team_id,
    COUNT(*) AS matches_played
FROM (
    SELECT home_team_id AS team_id FROM Matches
    UNION ALL
    SELECT away_team_id AS team_id FROM Matches
) AS all_teams
GROUP BY team_id
```

Explanation: We count how many times each team_id appears in the combined list to get matches_played.

## Step 3: Calculate team statistics separately for home and away matches

```SQL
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
)
```

Explanation: We create two CTEs (Common Table Expressions):

1. `home_stats`: Calculate statistics when teams play at home
2. `away_stats`: Calculate statistics when teams play away

In each CTE, we:

- Group by the team ID
- Count matches played
- Sum points based on match results
- Sum goals scored (goal_for)
- Sum goals conceded (goal_against)

## Step 4: Combine home and away statistics

```SQL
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
```

Explanation: We create a third CTE called `combined_stats` that combines the home and away statistics. We use UNION ALL to combine the data and then group by team_id to aggregate the statistics.

## Step 5: Join with Teams table and apply ordering

```SQL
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

Explanation: Finally, we join the combined statistics with the Teams table to get the team names, and apply the ordering as specified: points descending, goal_diff descending, and team_name ascending.

## Solution

*Solution coming soon.*
