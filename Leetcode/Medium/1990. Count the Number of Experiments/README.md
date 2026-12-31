---
Difficulty: Medium
Date: 2025-07-29
---

# 1990. Count the Number of Experiments

## Problem Understanding

This problem asks us to count experiments across all possible combinations of platforms (Android, IOS, Web) and experiment types (Reading, Sports, Programming). Importantly, we need to include all combinations in the output, even when there are zero experiments for a particular combination.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets.
