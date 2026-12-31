---
Difficulty: Medium
Date: 2025-07-29
---

# 3118. Friday Purchase III

Status: Not started
Difficulty: Intermediate
Pattern Group: Time Intelligence Questions
Category: CTE
Sub Category:
  - Left Outer Join
  - Order BY
Question Link: https://leetcode.com/problems/friday-purchase-iii
**Description**

Table: `Purchases`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
