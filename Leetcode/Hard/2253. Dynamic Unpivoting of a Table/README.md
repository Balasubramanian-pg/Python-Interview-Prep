---
Difficulty: Hard
Date: 2025-07-29
---

# 2253. Dynamic Unpivoting of a Table

## Problem Understanding

This is an unpivot problem - the opposite of the pivot problem we just solved. Now we need to:

1. Transform columns into rows where each store column becomes a row
2. Include only rows where the product has a non-null price in that store
3. The final result should have three columns: product_id, store, and price

Like the pivot problem, this requires dynamic SQL since we need to handle an unknown number of store columns.

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets.
