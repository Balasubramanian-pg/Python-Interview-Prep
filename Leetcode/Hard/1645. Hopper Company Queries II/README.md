---
Difficulty: Hard
Date: 2025-07-29
---

# 1645. Hopper Company Queries II

## Problem Summary

We need to calculate the percentage of working drivers for each month of 2020, where:

- A working driver is one who has at least one accepted ride during that month
- The percentage is calculated as (number of working drivers / number of available drivers) * 100
- Available drivers are those who joined by the end of that month
- If there are no available drivers, the percentage is 0
- Results should be rounded to 2 decimal places and ordered by month

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
