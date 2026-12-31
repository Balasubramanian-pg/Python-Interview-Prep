---
Difficulty: Hard
Date: 2025-07-29
---

# 2153. The Number of Passengers in Each Bus II

## Problem Understanding

In plain English, we need to:

1. Determine how many passengers each bus picks up, considering bus capacity
2. A passenger can use a bus if they arrived at or before the bus
3. A passenger can only use the earliest available bus after they arrive
4. If more passengers are waiting than the bus capacity, only the earliest arriving passengers (up to capacity) will get on
5. Return the count of passengers per bus, sorted by bus_id

This is more complex than the previous problem because we need to handle bus capacity limits.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
