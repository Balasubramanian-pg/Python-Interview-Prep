---
Difficulty: Medium
Date: 2025-07-29
---

# 1875. Group Employees of the Same Salary

## Problem Understanding

This problem asks us to:

1. Group employees into teams where all team members have the same salary
2. Teams must have at least 2 employees
3. All employees with the same salary must be in the same team
4. Employees with unique salaries are not assigned to teams
5. Team IDs are based on the rank of team salaries (lowest salary = team_id 1)
6. Return the result ordered by team_id, then employee_id

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH TeamSalaries AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary) AS team_id
    FROM Employees
    GROUP BY salary
    HAVING COUNT(*) >= 2
)
SELECT e.employee_id, e.name, e.salary, t.team_id
FROM Employees e
JOIN TeamSalaries t ON e.salary = t.salary
ORDER BY t.team_id, e.employee_id
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
