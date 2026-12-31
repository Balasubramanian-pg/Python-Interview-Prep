---
Difficulty: Medium
Date: 2025-07-29
---

# 1843. Suspicious Bank Accounts

## Problem Understanding

We need to identify suspicious bank accounts where:

1. The total income (sum of 'Creditor' transactions) exceeds the max_income
2. This happens for at least two consecutive months

Let's break this down step-by-step:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
