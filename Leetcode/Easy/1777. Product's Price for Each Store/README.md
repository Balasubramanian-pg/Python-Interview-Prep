---
Difficulty: Easy
Date: 2025-07-29
---

# 1777. Product's Price for Each Store

## Problem Summary

We need to transform the data from a row-based format (where each row has a product_id, store, and price) to a column-based format (where each row has a product_id and columns for each store's price).

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic.
