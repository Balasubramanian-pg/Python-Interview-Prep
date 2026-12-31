---
Difficulty: Easy
Date: 2025-07-29
---

# 1795. Rearrange Products Table

## Rearranging Product Store Data into Rows

To solve this problem, I need to transform the wide format table (with store columns) into a long format table (with store rows), while excluding any product-store combinations where the price is NULL.

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets, `ORDER BY` to match required output ordering.
