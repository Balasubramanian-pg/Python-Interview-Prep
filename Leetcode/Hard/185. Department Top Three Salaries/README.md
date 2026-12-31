---
Difficulty: Hard
Date: 2025-07-29
---

# 185. Department Top Three Salaries

## Problem

A **high earner** in a department is an employee whose salary is in the **top three unique salaries** for that department. Find all high earners across all departments.

**Tables:**
- **`Employee`**: `id` (`int`, PK), `name` (`varchar`), `salary` (`int`), `departmentId` (`int`, FK)
- **`Department`**: `id` (`int`, PK), `name` (`varchar`)

**Output:**
Return `Department`, `Employee`, and `Salary` in any order.

## Solution

### Approach

Use `DENSE_RANK()` partitioned by `departmentId` ordered by `salary DESC` so tied salaries share a rank, then keep `rn <= 3`.
