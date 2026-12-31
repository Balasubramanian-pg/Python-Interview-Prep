---
Difficulty: Medium
Date: 2025-07-29
---

# 2142. The Number of Passengers in Each Bus I

## Problem Understanding

In plain English, we need to:

1. Determine how many passengers each bus picks up
2. A passenger can use a bus if they arrived at the station before or at the same time as the bus
3. A passenger can only use the first available bus after they arrive
4. Return the count of passengers per bus, sorted by bus_id

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
