---
Difficulty: Medium
Date: 2025-07-29
---

# 3338. Second Highest Salary II

## Problem

Find all employees who earn the **second-highest distinct salary** within their department. If a department does not have a second-highest salary, omit it.

**Table:**
- **`employees`**: `emp_id` (`int`, PK), `salary` (`int`), `dept` (`varchar`)

**Output:**
Return `emp_id` and `dept`, ordered by `emp_id ASC`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedSalaries AS (
    SELECT
        emp_id,
        dept,
        salary,
        DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) as salary_rank
    FROM
        employees
)
SELECT
    emp_id,
    dept
FROM
    RankedSalaries
WHERE
    salary_rank = 2
ORDER BY
    emp_id ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
