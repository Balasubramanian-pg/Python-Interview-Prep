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

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH OrderedMatches AS (
    SELECT
        player_id,
        match_day,
        result,
        ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY match_day) AS match_num
    FROM Matches
),
GroupedWins AS (
    SELECT
        player_id,
        match_day,
        result,
        match_num,
        match_num - ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY match_day) AS win_group
    FROM OrderedMatches
    WHERE result = 'Win'
),
WinStreaks AS (
    SELECT
        player_id,
        COUNT(*) AS streak_length
    FROM GroupedWins
    GROUP BY player_id, win_group
),
MaxStreaks AS (
    SELECT
        player_id,
        COALESCE(MAX(streak_length), 0) AS longest_streak
    FROM WinStreaks
    GROUP BY player_id
)

SELECT
    p.player_id,
    COALESCE(m.longest_streak, 0) AS longest_streak
FROM (SELECT DISTINCT player_id FROM Matches) p
LEFT JOIN MaxStreaks m ON p.player_id = m.player_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
