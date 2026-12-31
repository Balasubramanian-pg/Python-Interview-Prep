---
Difficulty: Easy
Date: 2025-07-29
---

# 181. Employees Earning More Than Their Managers

## Finding Employees Who Earn More Than Their Managers

To solve this problem, I need to find employees whose salary is higher than their manager's salary. The key is to join the Employee table with itself to compare each employee's salary with their manager's salary.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m ON e.managerId = m.id
WHERE e.salary > m.salary;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
