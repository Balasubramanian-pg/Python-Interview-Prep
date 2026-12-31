---
Difficulty: Medium
Date: 2025-07-29
---

# 2988. Manager of the Largest Department

Status: Not started
Difficulty: Intermediate
Pattern Group: Hierarchy
Category: Window Function
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/manager-of-the-largest-department
**Description**

Table: `Employees`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH DepartmentSizes AS (
    SELECT
        emp_id,
        emp_name,
        dep_id,
        position,
        COUNT(emp_id) OVER (PARTITION BY dep_id) AS dept_size
    FROM Employees
),
RankedDepartments AS (
    SELECT
        emp_id,
        emp_name,
        dep_id,
        position,
        dept_size,
        DENSE_RANK() OVER (ORDER BY dept_size DESC) AS dept_rank
    FROM DepartmentSizes
)
SELECT
    emp_name AS manager_name,
    dep_id
FROM RankedDepartments
WHERE dept_rank = 1
AND position = 'Manager'
ORDER BY dep_id ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
