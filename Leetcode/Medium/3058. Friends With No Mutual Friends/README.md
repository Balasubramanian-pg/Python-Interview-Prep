---
Difficulty: Medium
Date: 2025-07-29
---

# 3058. Friends With No Mutual Friends

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/friends-with-no-mutual-friends
**Description**

Table: `Friends`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
