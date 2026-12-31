---
Difficulty: Medium
Date: 2025-07-29
---

# 570. Managers with at Least 5 Direct Reports

## 570. Managers with at Least 5 Direct Reports all managers who have at least five direct reports.

**Tables:**

### 1. `Employee` Table

This table contains information about employees and their managers.

| Column Name | Type    | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `id`          | `int`     | Primary key, unique identifier for each employee.                           |
| `name`        | `varchar` | Name of the employee.                                                     |
| `department`  | `varchar` | Department the employee belongs to.                                       |
| `managerId`   | `int`     | ID of the employee's manager.  `NULL` if the employee has no manager. |

**Primary Key:** `id`

**Constraints:**

*   A manager is identified by being referenced in the `managerId` column of other employees.
*   We need to find managers who have 5 or more employees reporting directly to them.
*   No employee is their own manager.

**Example Input:**

**`Employee` Table:**

| id  | name  | department | managerId |
| --- | ----- | ---------- | --------- |
| 101 | John  | A          | null      |
| 102 | Dan   | A          | 101       |
| 103 | James | A          | 101       |
| 104 | Amy   | A          | 101       |
| 105 | Anne  | A          | 101       |
| 106 | Ron   | B          | 101       |

**Expected Output:**

| name |
| ---- |
| John |

**Explanation of Example Output:**

*   **John (id=101):** Has 5 direct reports: Dan (102), James (103), Amy (104), Anne (105), and Ron (106). Therefore, John is a manager with at least five direct reports.
*   **Dan (id=102), James (id=103), Amy (id=104), Anne (id=105), Ron (id=106):** These employees have managers (or no manager in the case of John), but they are not managers themselves based on the input data (no other employee reports to them).

Thus, only John is identified as a manager with at least five direct reports.

## Understanding the Problem

Imagine you have a company's employee list showing:
- Each employee's ID and name
- Their department
- The ID of their manager (boss)

We need to find **which managers have 5 or more employees reporting directly to them**.

## Real-World Analogy

Think of this like a school:
- Teachers are "managers"
- Students are "employees" who report to a teacher
- We want to find which teachers have 5 or more students in their class

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
-- Step 1: Find manager IDs with 5+ direct reports
SELECT managerId
FROM Employee
WHERE managerId IS NOT NULL  -- Ignore employees without managers
GROUP BY managerId           -- Group counts by manager
HAVING COUNT(*) >= 5         -- Only keep managers with 5+ counts

-- Step 2: Join with Employee table to get names
SELECT e.name
FROM Employee e
JOIN (
    -- This is our Step 1 query embedded here
    SELECT managerId
    FROM Employee
    WHERE managerId IS NOT NULL
    GROUP BY managerId
    HAVING COUNT(*) >= 5
) managers ON e.id = managers.managerId;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
