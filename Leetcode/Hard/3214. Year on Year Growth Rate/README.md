---
Difficulty: Hard
Date: 2025-07-29
---

# 3214. Year on Year Growth Rate

Status: Not started
Difficulty: Hard
Question Link: https://leetcode.com/problems/year-on-year-growth-rate
**Description**

Table: `user_transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.
