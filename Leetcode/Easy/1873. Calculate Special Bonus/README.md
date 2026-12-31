---
Difficulty: Easy
Date: 2025-07-29
---

# 1873. Calculate Special Bonus

## Calculating Employee Bonuses

To solve this problem, I need to calculate bonuses for employees based on two conditions:

1. The employee ID must be odd
2. The employee's name must not start with 'M'  
    If both conditions are met, the bonus equals the salary; otherwise, it's 0.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    employee_id,
    CASE
        WHEN employee_id % 2 = 1 AND name NOT LIKE 'M%' THEN salary
        ELSE 0
    END AS bonus
FROM
    Employees
ORDER BY
    employee_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
