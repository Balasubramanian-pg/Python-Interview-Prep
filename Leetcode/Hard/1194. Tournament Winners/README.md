---
Difficulty: Hard
Date: 2025-07-29
---

# 1194. Tournament Winners

## Problem Understanding

We have two tables:

1. `Players` - Contains player_id and group_id
2. `Matches` - Contains match details with first_player, second_player and their respective scores

The goal is to find the player with the highest total score in each group. If there's a tie, the player with the lowest player_id wins.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH PlayerScores AS (
    SELECT
        p.player_id,
        p.group_id,
        SUM(
            CASE
                WHEN m.first_player = p.player_id THEN m.first_score
                WHEN m.second_player = p.player_id THEN m.second_score
                ELSE 0
            END
        ) AS total_score
    FROM
        Players p
    LEFT JOIN
        Matches m ON p.player_id = m.first_player OR p.player_id = m.second_player
    GROUP BY
        p.player_id, p.group_id
)

SELECT
    group_id,
    player_id
FROM (
    SELECT
        group_id,
        player_id,
        total_score,
        RANK() OVER (PARTITION BY group_id ORDER BY total_score DESC, player_id ASC) as player_rank
    FROM
        PlayerScores
) RankedPlayers
WHERE
    player_rank = 1;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
