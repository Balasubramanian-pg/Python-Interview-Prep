---
Difficulty: Medium
Date: 2025-07-29
---

# 3182. Find Top Scoring Students

Status: Not started
Difficulty: Intermediate
Category: Multiple Joins
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/find-top-scoring-students
**Description**

Table: `students`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
