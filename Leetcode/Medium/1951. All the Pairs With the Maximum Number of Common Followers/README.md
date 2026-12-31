---
Difficulty: Medium
Date: 2025-07-29
---

# 1951. All the Pairs With the Maximum Number of Common Followers

## Problem Understanding

This problem asks us to:

1. Find all pairs of users and count their common followers
2. Identify the maximum count of common followers
3. Return all pairs that have this maximum count
4. Ensure user1_id < user2_id in our output

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.
