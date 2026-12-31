---
Difficulty: Medium
Date: 2025-07-29
---

# 1811. Find Interview Candidates

## Problem Understanding

The problem requires finding all "interview candidates" based on two conditions:

1. Users who won any medal (gold, silver, or bronze) in at least 3 consecutive contests
2. Users who won the gold medal in at least 3 different contests (not necessarily consecutive)

We need to query the `name` and `mail` of these users from the `Users` table.

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
