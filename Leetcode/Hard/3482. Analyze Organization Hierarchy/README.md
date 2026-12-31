---
Difficulty: Hard
Date: 2025-07-29
---

# 3482. Analyze Organization Hierarchy

## Problem Understanding
We need to analyze an organizational hierarchy by:
1. Determining each employee's level (CEO is level 1, direct reports level 2, etc.)
2. Calculating team size for managers (total direct and indirect reports)
3. Calculating salary budget for managers (sum of all subordinate salaries including their own)
4. Ordering results by level (ascending), then budget (descending), then name (ascending)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
