---
Difficulty: Medium
Date: 2025-07-29
---

# 1468. Calculate Salaries

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Case
  - Join
Question Link: https://leetcode.com/problems/calculate-salaries
**Description**

Table `Salaries`:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
WITH CompanyMaxSalary AS (
    SELECT
        company_id,
        MAX(salary) AS max_salary
    FROM
        Salaries
    GROUP BY
        company_id
),
TaxRates AS (
    SELECT
        company_id,
        CASE
            WHEN max_salary < 1000 THEN 0
            WHEN max_salary BETWEEN 1000 AND 10000 THEN 24
            ELSE 49
        END AS tax_rate
    FROM
        CompanyMaxSalary
)
SELECT
    s.company_id,
    s.employee_id,
    s.employee_name,
    ROUND(s.salary * (1 - t.tax_rate/100)) AS salary
FROM
    Salaries s
JOIN
    TaxRates t ON s.company_id = t.company_id
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
