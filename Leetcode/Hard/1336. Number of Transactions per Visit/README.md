---
Difficulty: Hard
Date: 2025-07-29
---

# 1336. Number of Transactions per Visit

## Problem Understanding

The problem asks us to:

1. Count the number of transactions done per visit to the bank
2. Count how many visitors fall into each transaction count category
3. Include all transaction counts from 0 up to the maximum
4. Order the results by transaction count

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
