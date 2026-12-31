---
Difficulty: Hard
Date: 2025-07-29
---

# 185. Department Top Three Salaries

## Problem

A **high earner** in a department is an employee whose salary is in the **top three unique salaries** for that department. Find all high earners across all departments.

**Tables:**
- **`Employee`**: `id` (`int`, PK), `name` (`varchar`), `salary` (`int`), `departmentId` (`int`, FK)
- **`Department`**: `id` (`int`, PK), `name` (`varchar`)

**Output:**
Return `Department`, `Employee`, and `Salary` in any order.

## Solution

### Approach

Use `DENSE_RANK()` partitioned by `departmentId` ordered by `salary DESC` so tied salaries share a rank, then keep `rn <= 3`.

### Reference SQL Solution

```sql
WITH Ranked AS (
    SELECT
        d.name AS Department,
        e.name AS Employee,
        e.salary AS Salary,
        DENSE_RANK() OVER (PARTITION BY e.departmentId ORDER BY e.salary DESC) AS rnk
    FROM Employee e
    JOIN Department d
      ON e.departmentId = d.id
)
SELECT Department, Employee, Salary
FROM Ranked
WHERE rnk <= 3;
```

### Edge Cases & Review Notes

- Use `DENSE_RANK()`, not `RANK()` or `ROW_NUMBER()`, because the problem asks for top 3 **unique** salaries.
- Result ordering is not constrained.
