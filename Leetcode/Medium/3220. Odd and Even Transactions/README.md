---
Difficulty: Medium
Date: 2025-07-29
---

# 3220. Odd and Even Transactions

Status: Not started
Difficulty: Intermediate
Category: Conditional Select
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/odd-and-even-transactions
**Description**

Table: `transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
