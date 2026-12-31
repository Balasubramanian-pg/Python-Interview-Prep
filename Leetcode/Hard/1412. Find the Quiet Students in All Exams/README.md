---
Difficulty: Hard
Date: 2025-07-29
---

# 1412. Find the Quiet Students in All Exams

Status: Not started
Difficulty: Hard
Category: Window Function
Question Link: https://leetcode.com/problems/find-the-quiet-students-in-all-exams
**Description**

Table: `Student`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
