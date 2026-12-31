---
Difficulty: Easy
Date: 2025-07-29
---

# 1303. Find the Team Size

## Problem Overview

We need to calculate how many employees are in each team and then map that number back to each individual employee.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.
