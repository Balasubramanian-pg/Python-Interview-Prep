---
Difficulty: Medium
Date: 2025-07-29
---

# 1709. Biggest Window Between Visits

## Problem Summary

We need to find the largest window (in days) between consecutive visits for each user. For the last visit of each user, we need to calculate the window between that visit and January 1, 2021.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
