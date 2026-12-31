---
Difficulty: Hard
Date: 2025-07-29
---

# 2004. The Number of Seniors and Juniors to Join the Company

## Problem Understanding

This problem asks us to:

1. Hire the maximum number of seniors first, within a $70,000 budget
2. Use the remaining budget to hire the maximum number of juniors
3. Report the number of seniors and juniors hired

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
