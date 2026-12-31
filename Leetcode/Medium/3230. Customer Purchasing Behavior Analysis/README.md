---
Difficulty: Medium
Date: 2025-07-29
---

# 3230. Customer Purchasing Behavior Analysis

Status: Not started
Difficulty: Intermediate
Category: Row Number()
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/customer-purchasing-behavior-analysis
**Description**

Table: `Transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
