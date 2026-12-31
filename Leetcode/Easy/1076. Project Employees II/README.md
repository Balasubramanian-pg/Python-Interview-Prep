---
Difficulty: Easy
Date: 2025-07-29
---

# 1076. Project Employees II

## Finding Projects with the Most Employees

Let me solve this problem step by step while explaining my thought process.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT project_id
FROM Project
GROUP BY project_id
HAVING COUNT(employee_id) = (
    SELECT MAX(emp_count)
    FROM (
        SELECT COUNT(employee_id) AS emp_count
        FROM Project
        GROUP BY project_id
    ) AS counts
);
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
