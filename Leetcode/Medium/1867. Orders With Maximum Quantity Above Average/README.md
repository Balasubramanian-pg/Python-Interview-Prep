---
Difficulty: Medium
Date: 2025-07-29
---

# 1867. Orders With Maximum Quantity Above Average

## Problem Understanding

An "imbalanced order" is defined as one where the maximum quantity of any product in the order is strictly greater than the average quantity of every order (including itself). We need to:

1. Calculate the average quantity for each order
2. Find the maximum quantity for each order
3. Identify orders where the maximum quantity is greater than the average quantity of ALL orders

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.
