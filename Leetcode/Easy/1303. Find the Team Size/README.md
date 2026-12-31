---
Difficulty: Easy
Date: 2025-07-29
---

# 1303. Find the Team Size

## Problem Overview

We need to calculate how many employees are in each team and then map that number back to each individual employee.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH
    T AS (
        SELECT team_id, COUNT(1) AS team_size
        FROM Employee
        GROUP BY 1
    )
SELECT employee_id, team_size
FROM
    Employee
    JOIN T USING (team_id);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
