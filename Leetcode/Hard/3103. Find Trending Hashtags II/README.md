---
Difficulty: Hard
Date: 2025-07-29
---

# 3103. Find Trending Hashtags II

Status: Not started
Difficulty: Hard
Category: Recrusive CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/find-trending-hashtags-ii
**Description**

Table: `Tweets`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
