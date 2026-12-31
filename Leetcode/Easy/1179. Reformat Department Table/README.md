---
Difficulty: Easy
Date: 2025-07-29
---

# 1179. Reformat Department Table

## Problem

Pivot the `Department` table so there is one row per department `id` and a revenue column for each month (`Jan_Revenue` through `Dec_Revenue`).

**Table:**
- **`Department`**: `id` (`int`), `revenue` (`int`), `month` (`varchar`) — PK `(id, month)`

**Output:**
Return `id`, `Jan_Revenue`, `Feb_Revenue`, ..., `Dec_Revenue` in any order.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    id,
    MAX(CASE WHEN month = 'Jan' THEN revenue END) AS Jan_Revenue,
    MAX(CASE WHEN month = 'Feb' THEN revenue END) AS Feb_Revenue,
    MAX(CASE WHEN month = 'Mar' THEN revenue END) AS Mar_Revenue,
    MAX(CASE WHEN month = 'Apr' THEN revenue END) AS Apr_Revenue,
    MAX(CASE WHEN month = 'May' THEN revenue END) AS May_Revenue,
    MAX(CASE WHEN month = 'Jun' THEN revenue END) AS Jun_Revenue,
    MAX(CASE WHEN month = 'Jul' THEN revenue END) AS Jul_Revenue,
    MAX(CASE WHEN month = 'Aug' THEN revenue END) AS Aug_Revenue,
    MAX(CASE WHEN month = 'Sep' THEN revenue END) AS Sep_Revenue,
    MAX(CASE WHEN month = 'Oct' THEN revenue END) AS Oct_Revenue,
    MAX(CASE WHEN month = 'Nov' THEN revenue END) AS Nov_Revenue,
    MAX(CASE WHEN month = 'Dec' THEN revenue END) AS Dec_Revenue
FROM
    Department
GROUP BY
    id
ORDER BY
    id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
