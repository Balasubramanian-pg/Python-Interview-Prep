---
Difficulty: Easy
Date: 2025-07-29
---

# 1294. Weather Type in Each Country

## Problem Understanding

We need to:

1. Find the average weather state for each country specifically for November 2019
2. Classify each country's average weather as:
    - Cold: average ≤ 15
    - Hot: average ≥ 25
    - Warm: 15 < average < 25
3. Join with the Countries table to show country names in the result

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic.
