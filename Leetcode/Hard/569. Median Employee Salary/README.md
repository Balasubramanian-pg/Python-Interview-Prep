---
Difficulty: Hard
Date: 2025-07-29
---

# 569. Median Employee Salary

Status: Done
Difficulty: Intermediate
Category: Window Function
Sub Category:
  - CTE
  - OR
  - Row Number ()
Question Link: https://leetcode.com/problems/median-employee-salary/
**Description**

Table: `Employee`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH t AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY company
            ORDER BY salary ASC, id ASC  -- Tie-breaker added
        ) AS rk,
        COUNT(id) OVER (PARTITION BY company) AS n
    FROM Employee
)
SELECT
    id,
    company,
    salary
FROM t
WHERE
    (n % 2 = 0 AND rk BETWEEN n/2 AND n/2 + 1)
    OR (n % 2 = 1 AND rk = (n+1)/2);
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
