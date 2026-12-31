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
