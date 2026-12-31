---
Difficulty: Hard
Date: 2025-07-29
---

# 1651. Hopper Company Queries III

## Problem Summary

We need to compute the average ride distance and average ride duration for every 3-month window from January to October 2020. Each window is calculated by summing the total ride distances and durations for the three months and dividing by 3. Results should be rounded to two decimal places and ordered by the starting month.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
