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
