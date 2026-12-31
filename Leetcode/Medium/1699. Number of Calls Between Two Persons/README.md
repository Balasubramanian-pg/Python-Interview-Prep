---
Difficulty: Medium
Date: 2025-07-29
---

# 1699. Number of Calls Between Two Persons

## Problem Summary

We need to:

1. Report the number of calls and the total call duration between each pair of distinct persons
2. Ensure person1 < person2 for each pair
3. Count calls in both directions as part of the same pair

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic.
