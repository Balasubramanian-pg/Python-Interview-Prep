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
