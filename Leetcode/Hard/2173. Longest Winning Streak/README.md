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
