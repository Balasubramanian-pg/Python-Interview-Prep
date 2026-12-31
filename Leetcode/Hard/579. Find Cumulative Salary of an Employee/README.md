---
Difficulty: Hard
Date: 2025-07-29
---

# 579. Find Cumulative Salary of an Employee

Status: Not started
Difficulty: Hard
Pattern Group: Cumulative
Category: Window Function
Sub Category:
  - Group BY
  - Order BY
  - WHERE
Question Link: https://leetcode.com/problems/find-cumulative-salary-of-an-employee
**Description**

Table: `Employee`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    id,
    month,
    SUM(salary) OVER (
        PARTITION BY id
        ORDER BY month
        RANGE BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS Salary
FROM Employee
WHERE (id, month) NOT IN (
    SELECT id, MAX(month)
    FROM Employee
    GROUP BY id
)
ORDER BY id, month DESC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
