---
Difficulty: Easy
Date: 2025-07-29
---

# 1741. Find Total Time Spent by Each Employee

## Calculating Total Office Time per Employee per Day

To solve this problem, I need to calculate the total time each employee spent in the office each day by summing up the time differences between their out_time and in_time for all office visits on that day.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    event_day AS day,
    emp_id,
    SUM(out_time - in_time) AS total_time
FROM
    Employees
GROUP BY
    emp_id, event_day
ORDER BY
    day, emp_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
