---
Difficulty: Hard
Date: 2025-07-29
---

# 3268. Find Overlapping Shifts II

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/find-overlapping-shifts-ii
**Description**

Table: `EmployeeShifts`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.
