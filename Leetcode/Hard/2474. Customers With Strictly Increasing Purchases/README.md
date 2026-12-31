---
Difficulty: Hard
Date: 2025-07-29
---

# 2474. Customers With Strictly Increasing Purchases

Status: Not started
Difficulty: Easy
Category: CTE
Question Link: https://leetcode.com/problems/customers-with-strictly-increasing-purchases
**Description**

Table: `Orders`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.
