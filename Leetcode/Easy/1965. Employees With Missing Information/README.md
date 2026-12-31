---
Difficulty: Easy
Date: 2025-07-29
---

# 1965. Employees With Missing Information

## Finding Employees with Missing Information

To solve this problem, I need to identify employees who have either:

1. No name in the Employees table (but exist in Salaries), or
2. No salary in the Salaries table (but exist in Employees)

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
