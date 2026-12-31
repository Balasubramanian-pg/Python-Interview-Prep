---
Difficulty: Hard
Date: 2025-07-29
---

# 3384. Team Dominance by Pass Success

Status: Not started
Difficulty: Hard
Pattern Group: Sports Analytics
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/team-dominance-by-pass-success
**Description**

Table: `Teams`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
