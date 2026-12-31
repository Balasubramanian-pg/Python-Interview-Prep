---
Difficulty: Medium
Date: 2025-07-29
---

# 2112. The Airport With the Most Traffic

## Problem Understanding

In plain English, we need to:

1. Count the total number of flights that each airport was involved in
2. This includes both departures from and arrivals to that airport
3. Find the airport(s) with the maximum count
4. Return the airport ID(s)

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `UNION` to combine result sets.
