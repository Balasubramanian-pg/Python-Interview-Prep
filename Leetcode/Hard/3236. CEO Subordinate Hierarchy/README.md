---
Difficulty: Hard
Date: 2025-07-29
---

# 3236. CEO Subordinate Hierarchy

Status: Not started
Difficulty: Hard
Category: Join
Sub Category:
  - CTE
  - Union
Question Link: https://leetcode.com/problems/ceo-subordinate-hierarchy
**Description**

Table: `Employees`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CEO AS (
    SELECT
        employee_id AS ceo_id,
        salary AS ceo_salary
    FROM
        Employees
    WHERE
        manager_id IS NULL
),
Hierarchy AS (
    SELECT
        e.employee_id AS subordinate_id,
        e.employee_name AS subordinate_name,
        1 AS hierarchy_level,
        e.manager_id
    FROM
        Employees e
    JOIN
        CEO c ON e.manager_id = c.ceo_id

    UNION ALL

    SELECT
        e.employee_id,
        e.employee_name,
        h.hierarchy_level + 1,
        e.manager_id
    FROM
        Employees e
    JOIN
        Hierarchy h ON e.manager_id = h.subordinate_id
)
SELECT
    h.subordinate_id,
    h.subordinate_name,
    h.hierarchy_level,
    (c.ceo_salary - e.salary) AS salary_difference
FROM
    Hierarchy h
JOIN
    Employees e ON h.subordinate_id = e.employee_id
CROSS JOIN
    CEO c
ORDER BY
    h.hierarchy_level ASC, h.subordinate_id ASC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
