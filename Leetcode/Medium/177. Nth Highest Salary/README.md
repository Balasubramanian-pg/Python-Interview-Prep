---
Difficulty: Medium
Date: 2025-07-29
---

# 177. Nth Highest Salary

## Problem Statement

The goal is to find the nth highest distinct salary from the `Employee` table. If there are fewer than n distinct salaries, return `null`.

## Example

### Example 1

**Input:**

**Employee Table:**

| id | salary |
|----|--------|
| 1  | 100    |
| 2  | 200    |
| 3  | 300    |

**n = 2**

**Output:**

| getNthHighestSalary(2) |
|------------------------|
| 200                    |

### Example 2

**Input:**

**Employee Table:**

| id | salary |
|----|--------|
| 1  | 100    |

**n = 2**

**Output:**

| getNthHighestSalary(2) |
|------------------------|
| null                   |

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    DISTINCT salary
FROM
    Employee
ORDER BY
    salary DESC
LIMIT 1 OFFSET n - 1;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
