---
Difficulty: Easy
Date: 2025-07-29
---

# 183. Customers Who Never Order

## Finding Customers Who Never Ordered

To solve this problem, I need to identify customers who have never placed any orders. This requires comparing the Customers table with the Orders table to find customers whose IDs don't appear in the Orders table.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.
