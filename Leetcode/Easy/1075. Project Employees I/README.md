---
Difficulty: Easy
Date: 2025-07-29
---

# 1075. Project Employees I

Status: Not started
Difficulty: Easy
Category: Conditional Select
Table: `Project`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    Project.project_id,
    ROUND(AVG(Employee.experience_years), 2) AS average_years
FROM Project
JOIN Employee ON Project.employee_id = Employee.employee_id
GROUP BY Project.project_id;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
