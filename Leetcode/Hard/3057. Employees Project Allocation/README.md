---
Difficulty: Hard
Date: 2025-07-29
---

# 3057. Employees Project Allocation

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/employees-project-allocation
**Description**

Table: `Project`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH EmployeeWorkload AS (
    SELECT
        e.team,
        e.employee_id,
        SUM(p.workload) AS total_workload
    FROM Employees e
    JOIN Project p ON e.employee_id = p.employee_id
    GROUP BY
        e.team, e.employee_id
),
TeamAvgWorkload AS (
    SELECT
        team,
        AVG(total_workload) AS avg_workload
    FROM EmployeeWorkload
    GROUP BY team
)
SELECT
    p.employee_id,
    p.project_id,
    e.name AS employee_name,
    p.workload AS project_workload
FROM Project p
JOIN Employees e ON p.employee_id = e.employee_id
JOIN TeamAvgWorkload t ON e.team = t.team
WHERE p.workload > t.avg_workload
ORDER BY p.employee_id, p.project_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
