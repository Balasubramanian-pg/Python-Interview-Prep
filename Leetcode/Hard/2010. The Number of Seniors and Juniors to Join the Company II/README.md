---
Difficulty: Hard
Date: 2025-07-29
---

# 2010. The Number of Seniors and Juniors to Join the Company II

## Problem Understanding

This problem asks us to:

1. First hire seniors with the smallest salaries until we can't hire any more
2. Then use the remaining budget to hire juniors with the smallest salaries
3. Return the employee_ids of all hired candidates

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
