---
Difficulty: Hard
Date: 2025-07-29
---

# 2720. Popularity Percentage

Status: Not started
Difficulty: Hard
Category: Window Function
Sub Category:
  - Union
Question Link: https://leetcode.com/problems/popularity-percentage
**Description**

Table: `Friends`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `ORDER BY` to match required output ordering.
