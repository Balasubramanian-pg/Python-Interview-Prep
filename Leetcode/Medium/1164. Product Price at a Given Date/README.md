---
Difficulty: Medium
Date: 2025-07-29
---

# 1164. Product Price at a Given Date

## Problem

Find the price of **all products** on **`2019-08-16`**. Assume every product starts with a default price of **`10`** before its first recorded price change.

**Table:**
- **`Products`**: `product_id` (`int`), `new_price` (`int`), `change_date` (`date`) — PK `(product_id, change_date)`

**Output:**
Return `product_id` and `price` in any order.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.
