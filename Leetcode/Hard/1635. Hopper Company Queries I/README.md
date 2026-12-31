---
Difficulty: Hard
Date: 2025-07-29
---

# 1635. Hopper Company Queries I

## Problem Summary

We need to generate a monthly report for 2020 showing:

1. The number of active drivers by the end of each month
2. The number of accepted rides in each month  
    The results should be ordered by month (1-12).  
    

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
