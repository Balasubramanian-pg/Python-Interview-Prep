---
Difficulty: Medium
Date: 2025-07-29
---

# 2159. Order Two Columns Independently

## Problem Understanding

In plain English, we need to:

1. Return all rows from the Data table
2. Order first_col in ascending order (smallest to largest)
3. Order second_col in descending order (largest to smallest)
4. These orderings should be applied independently

The key insight here is that we need to order the two columns independently, not sort the entire rows based on both columns.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.
