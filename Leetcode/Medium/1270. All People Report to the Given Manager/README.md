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
