---
Difficulty: Medium
Date: 2025-07-29
---

# 1270. All People Report to the Given Manager

## Problem Understanding

We need to find all employees who directly or indirectly report to the company head (employee_id = 1), where:

- Direct reports: Employees whose manager_id = 1
- Indirect reports: Employees who report to someone who ultimately reports to employee_id 1
- The depth of management hierarchy is at most 3 levels

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `UNION` to combine result sets.

### Reference SQL Solution

```sql
SELECT employee_id
FROM Employees
WHERE manager_id = 1 AND employee_id != 1
UNION
SELECT e1.employee_id
FROM Employees e1
JOIN Employees e2 ON e1.manager_id = e2.employee_id
WHERE e2.manager_id = 1 AND e1.employee_id != 1
UNION
SELECT e1.employee_id
FROM Employees e1
JOIN Employees e2 ON e1.manager_id = e2.employee_id
JOIN Employees e3 ON e2.manager_id = e3.employee_id
WHERE e3.manager_id = 1 AND e1.employee_id != 1;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
