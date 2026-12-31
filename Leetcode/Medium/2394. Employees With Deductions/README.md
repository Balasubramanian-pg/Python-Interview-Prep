---
Difficulty: Medium
Date: 2025-07-29
---

# 2394. Employees With Deductions

Status: Not started
Difficulty: Easy
Pattern Group: Employee Salary
Category: Join
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/employees-with-deductions
**Description**

Table: `Employees`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results.

### Reference SQL Solution

```sql
-- We need to identify employees who did not work their required hours in October 2022
-- For each employee, we need to calculate total working time across all sessions
-- Session time is calculated in minutes and rounded up (ceiling function)
-- Then convert minutes to hours and compare with needed_hours
-- Return employee_ids of those who did not meet their needed hours
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
