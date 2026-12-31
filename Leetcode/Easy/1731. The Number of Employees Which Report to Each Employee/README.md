---
Difficulty: Easy
Date: 2025-07-29
---

# 1731. The Number of Employees Which Report to Each Employee

Status: Not started
Difficulty: Easy
Category: Multiple Joins
Sub Category:
  - Self Join
Question Link: https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/
Table: `Employees`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    m.employee_id,
    m.name,
    COUNT(*) AS reports_count,
    ROUND(AVG(e.age)) AS average_age
FROM
    Employees e
JOIN
    Employees m ON e.reports_to = m.employee_id
GROUP BY
    m.employee_id, m.name
ORDER BY
    m.employee_id;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
