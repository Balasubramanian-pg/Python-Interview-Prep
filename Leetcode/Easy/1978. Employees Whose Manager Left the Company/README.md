---
Difficulty: Easy
Date: 2025-07-29
---

# 1978. Employees Whose Manager Left the Company

## Finding Employees with Low Salaries and Departed Managers

To solve this problem, I need to identify employees who:

1. Earn strictly less than $30,000, and
2. Have a manager who is no longer with the company (manager_id doesn't exist in the employee table)

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT employee_id
FROM Employees
WHERE salary < 30000
AND manager_id IS NOT NULL
AND manager_id NOT IN (SELECT employee_id FROM Employees)
ORDER BY employee_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
