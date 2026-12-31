---
Difficulty: Easy
Date: 2025-07-29
---

# 2668. Find Latest Salaries

Status: Not started
Difficulty: Easy
Pattern Group: Employee Salary
Category: CTE
Sub Category:
  - Row Number ()
Question Link: https://leetcode.com/problems/find-latest-salaries
**Description**

Table: `Salary`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedSalaries AS (
    SELECT
        emp_id,
        firstname,
        lastname,
        salary,
        department_id,
        ROW_NUMBER() OVER (PARTITION BY emp_id ORDER BY salary DESC) as rn
    FROM Salary
)
-- Select only the row with the highest salary for each employee (where rn = 1)
SELECT
    emp_id,
    firstname,
    lastname,
    salary,
    department_id
FROM RankedSalaries
WHERE rn = 1;
-- This gives us the highest salary record for each employee.
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
