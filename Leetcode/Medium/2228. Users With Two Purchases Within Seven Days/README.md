---
Difficulty: Medium
Date: 2025-07-29
---

# 2228. Users With Two Purchases Within Seven Days

## Problem Understanding

This problem asks us to find users who have made any two purchases that are at most 7 days apart. This means we need to:

1. Find all pairs of purchases for each user
2. Calculate the date difference between each pair
3. Select users who have at least one pair with a date difference ≤ 7 days
4. Order the results by user_id

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
