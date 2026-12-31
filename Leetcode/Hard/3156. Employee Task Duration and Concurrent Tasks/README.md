---
Difficulty: Hard
Date: 2025-07-29
---

# 3156. Employee Task Duration and Concurrent Tasks

Status: Not started
Difficulty: Hard
Category: Join
Sub Category:
  - AND
Question Link: https://leetcode.com/problems/employee-task-duration-and-concurrent-tasks
**Description**

Table: `Tasks`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
