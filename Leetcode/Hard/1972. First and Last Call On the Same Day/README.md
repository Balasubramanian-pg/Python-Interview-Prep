---
Difficulty: Hard
Date: 2025-07-29
---

# 1972. First and Last Call On the Same Day

## Problem Understanding

This problem asks us to:

1. Find users whose first and last calls on any day were with the same person
2. Count a user as being in a call regardless of whether they were the caller or recipient
3. Return the IDs of these users

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
