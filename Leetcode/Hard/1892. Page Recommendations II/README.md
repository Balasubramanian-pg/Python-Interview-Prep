---
Difficulty: Hard
Date: 2025-07-29
---

# 1892. Page Recommendations II

## Problem Understanding

This problem asks us to recommend pages to users based on these criteria:

1. A page is recommended to a user if at least one of their friends likes it
2. A page should not be recommended if the user already likes it
3. We need to count how many friends of each user like each recommended page
4. Return all recommendations for all users

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.
