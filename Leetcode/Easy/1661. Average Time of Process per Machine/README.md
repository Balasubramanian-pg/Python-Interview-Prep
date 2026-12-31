---
Difficulty: Easy
Date: 2025-07-29
---

# 1661. Average Time of Process per Machine

## Calculating Average Process Completion Time per Machine

To solve this problem, I need to calculate the average time each machine takes to complete its processes by:

1. Matching each process's start and end timestamps
2. Calculating the duration for each process
3. Averaging these durations for each machine
4. Rounding the result to 3 decimal places

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    a.machine_id,
    ROUND(AVG(b.timestamp - a.timestamp), 3) AS processing_time
FROM
    Activity a
JOIN
    Activity b ON a.machine_id = b.machine_id
    AND a.process_id = b.process_id
    AND a.activity_type = 'start'
    AND b.activity_type = 'end'
GROUP BY
    a.machine_id;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
