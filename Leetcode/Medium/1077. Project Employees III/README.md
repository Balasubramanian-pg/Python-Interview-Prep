---
Difficulty: Medium
Date: 2025-07-29
---

# 1077. Project Employees III

## Finding the Most Experienced Employees in Each Project

Let me solve this problem step by step while explaining my thought process.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    p.project_id,
    e.employee_id,
    e.name,
    e.experience_years
FROM
    Project p
JOIN
    Employee e ON p.employee_id = e.employee_id
JOIN (
    SELECT
        project_id,
        MAX(experience_years) AS max_exp
    FROM
        Project p
    JOIN
        Employee e ON p.employee_id = e.employee_id
    GROUP BY
        project_id
) max_exp ON p.project_id = max_exp.project_id
         AND e.experience_years = max_exp.max_exp
ORDER BY
    p.project_id,
    e.employee_id  -- or e.name
LIMIT 1 PER project_id;  -- MySQL syntax
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
