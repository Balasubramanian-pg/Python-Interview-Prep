---
Difficulty: Hard
Date: 2025-07-29
---

# 2252. Dynamic Pivoting of a Table

## Problem Understanding

This is a pivot table problem where we need to:

1. Transform rows into columns where each store becomes a column
2. Each product gets a single row with its price in each store
3. If a product is not sold in a store, the price should be null
4. Store columns should be sorted in lexicographical order

This is a more advanced SQL problem that requires dynamic SQL since we need to create columns based on the data in the table.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
