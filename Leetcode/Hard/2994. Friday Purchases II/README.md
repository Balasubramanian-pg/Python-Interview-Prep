---
Difficulty: Hard
Date: 2025-07-29
---

# 2994. Friday Purchases II

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
  - Recrusive CTE
Question Link: https://leetcode.com/problems/friday-purchases-ii
**Description**

Table: `Purchases`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
