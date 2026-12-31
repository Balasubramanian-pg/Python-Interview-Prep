---
Difficulty: Hard
Date: 2025-07-29
---

# 3482. Analyze Organization Hierarchy

## Problem Understanding
We need to analyze an organizational hierarchy by:
1. Determining each employee's level (CEO is level 1, direct reports level 2, etc.)
2. Calculating team size for managers (total direct and indirect reports)
3. Calculating salary budget for managers (sum of all subordinate salaries including their own)
4. Ordering results by level (ascending), then budget (descending), then name (ascending)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE hierarchy AS (
    -- Base case: CEO with level 1
    SELECT 
        employee_id,
        employee_name,
        manager_id,
        salary,
        department,
        1 AS level
    FROM Employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: employees with their level
    SELECT 
        e.employee_id,
        e.employee_name,
        e.manager_id,
        e.salary,
        e.department,
        h.level + 1 AS level
    FROM Employees e
    JOIN hierarchy h ON e.manager_id = h.employee_id
),

team_sizes AS (
    SELECT 
        m.employee_id,
        COUNT(r.employee_id) AS team_size
    FROM Employees m
    LEFT JOIN Employees r ON r.manager_id = m.employee_id OR 
                           EXISTS (
                               SELECT 1 FROM Employees 
                               WHERE manager_id = m.employee_id 
                               AND employee_id = r.manager_id
                           )
    GROUP BY m.employee_id
),

salary_budgets AS (
    WITH RECURSIVE manager_tree AS (
        SELECT 
            employee_id,
            employee_id AS root_manager
        FROM Employees
        
        UNION ALL
        
        SELECT 
            e.employee_id,
            mt.root_manager
        FROM Employees e
        JOIN manager_tree mt ON e.manager_id = mt.employee_id
    )
    
    SELECT 
        root_manager AS employee_id,
        SUM(salary) AS budget
    FROM manager_tree mt
    JOIN Employees e ON mt.employee_id = e.employee_id
    GROUP BY root_manager
)

SELECT 
    h.employee_id,
    h.employee_name,
    h.level,
    COALESCE(ts.team_size, 0) AS team_size,
    COALESCE(sb.budget, h.salary) AS budget
FROM hierarchy h
LEFT JOIN team_sizes ts ON h.employee_id = ts.employee_id
LEFT JOIN salary_budgets sb ON h.employee_id = sb.employee_id
ORDER BY 
    h.level ASC,
    budget DESC,
    h.employee_name ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
