---
Difficulty: Easy
Date: 2025-07-29
---

# 1241. Number of Comments per Post

Status: Not started
Difficulty: Easy
Category: Join
Sub Category:
  - Group BY
  - Order BY
Question Link: https://leetcode.com/problems/number-of-comments-per-post
**Description**

Table: `Submissions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates.
