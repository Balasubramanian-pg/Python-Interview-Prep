---
Difficulty: Easy
Date: 2025-07-29
---

# 1789. Primary Department for Each Employee

## Problem

Report each employee's **primary department**:
- If an employee belongs to only one department, return that department (even if `primary_flag = 'N'`).
- Otherwise, return the department where `primary_flag = 'Y'`.

**Table:**
- **`Employee`**: `employee_id` (`int`), `department_id` (`int`), `primary_flag` (`enum('Y', 'N')`) — PK `(employee_id, department_id)`

**Output:**
Return `employee_id` and `department_id` in any order.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT employee_id, department_id
FROM Employee
WHERE primary_flag = 'Y'

UNION

SELECT employee_id, department_id
FROM Employee
GROUP BY employee_id
HAVING COUNT(*) = 1

ORDER BY employee_id;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
