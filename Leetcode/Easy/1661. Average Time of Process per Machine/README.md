---
Difficulty: Easy
Date: 2025-07-29
---

# 1661. Average Time of Process per Machine

## Calculating Average Process Completion Time per Machine

To solve this problem, I need to calculate the average time each machine takes to complete its processes by:

1. Matching each process's start and end timestamps
2. Calculating the duration for each process
3. Averaging these durations for each machine
4. Rounding the result to 3 decimal places

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation.
