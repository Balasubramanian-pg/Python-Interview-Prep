---
Difficulty: Hard
Date: 2025-07-29
---

# 2173. Longest Winning Streak

## Problem Understanding

In plain English, we need to:

1. Find the longest winning streak for each player
2. A winning streak is consecutive wins without any draws or losses in between
3. Return the player_id and their longest streak

Let's build the solution incrementally:

## Step 1: Order matches by player and date

First, we need to ensure matches are in chronological order for each player:

```SQL
SELECT
    player_id,
    match_day,
    result
FROM Matches
ORDER BY player_id, match_day;
```

Explanation: This gives us the matches in chronological order for each player, which is necessary to identify consecutive wins.

## Step 2: Identify consecutive wins

To identify consecutive wins, we need to group wins that occur without interruption. One approach is to use a technique called "gaps and islands":

```SQL
WITH OrderedMatches AS (
    SELECT
        player_id,
        match_day,
        result,
        ROW_NUMBER() OVER (ORDER BY player_id, match_day) AS overall_row_num
    FROM Matches
),
WinMatches AS (
    SELECT
        player_id,
        match_day,
        overall_row_num,
        ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY match_day) AS win_row_num
    FROM OrderedMatches
    WHERE result = 'Win'
)
```

Explanation: We first assign row numbers to all matches. Then we filter for wins only and assign another row number. The difference between these row numbers will be constant for consecutive wins.

## Step 3: Group consecutive wins

```SQL
WITH OrderedMatches AS (
    SELECT
        player_id,
        match_day,
        result,
        ROW_NUMBER() OVER (ORDER BY player_id, match_day) AS overall_row_num
    FROM Matches
),
WinMatches AS (
    SELECT
        player_id,
        match_day,
        overall_row_num,
        ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY match_day) AS win_row_num
    FROM OrderedMatches
    WHERE result = 'Win'
),
WinStreaks AS (
    SELECT
        player_id,
        overall_row_num - win_row_num AS streak_group,
        COUNT(*) AS streak_length
    FROM WinMatches
    GROUP BY player_id, overall_row_num - win_row_num
)
```

Explanation: We group by the difference between row numbers, which identifies consecutive wins. Then we count the number of wins in each group, giving us the length of each streak.

## Step 4: Find the longest streak for each player

```SQL
WITH OrderedMatches AS (
    SELECT
        player_id,
        match_day,
        result,
        ROW_NUMBER() OVER (ORDER BY player_id, match_day) AS overall_row_num
    FROM Matches
),
WinMatches AS (
    SELECT
        player_id,
        match_day,
        overall_row_num,
        ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY match_day) AS win_row_num
    FROM OrderedMatches
    WHERE result = 'Win'
),
WinStreaks AS (
    SELECT
        player_id,
        overall_row_num - win_row_num AS streak_group,
        COUNT(*) AS streak_length
    FROM WinMatches
    GROUP BY player_id, overall_row_num - win_row_num
),
MaxStreaks AS (
    SELECT
        player_id,
        MAX(streak_length) AS longest_streak
    FROM WinStreaks
    GROUP BY player_id
)
```

Explanation: We calculate the maximum streak length for each player from our streaks.

## Step 5: Include players with no wins

```SQL
SELECT
    p.player_id,
    COALESCE(m.longest_streak, 0) AS longest_streak
FROM (SELECT DISTINCT player_id FROM Matches) p
LEFT JOIN MaxStreaks m ON p.player_id = m.player_id;
```

Explanation: We ensure all players are included, even those without any wins, by using a LEFT JOIN. If a player has no wins, their longest_streak is set to 0.

## Solution

*Solution coming soon.*
