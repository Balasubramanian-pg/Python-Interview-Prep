---
Difficulty: Medium
Date: 2025-07-29
---

# 1149. Article Views II

## Problem Analysis

From the Views table, we need to:

1. Group records by viewer_id and view_date
2. Count distinct articles viewed in each group
3. Filter for viewers who viewed more than one article
4. Return these viewer IDs in ascending order

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
