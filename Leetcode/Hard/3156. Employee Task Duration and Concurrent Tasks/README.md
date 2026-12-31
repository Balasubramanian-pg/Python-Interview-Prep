---
Difficulty: Hard
Date: 2025-07-29
---

# 3156. Employee Task Duration and Concurrent Tasks

Status: Not started
Difficulty: Hard
Category: Join
Sub Category:
  - AND
Question Link: https://leetcode.com/problems/employee-task-duration-and-concurrent-tasks
**Description**

Table: `Tasks`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- Step 1: Find the boundaries of each overlapping segment
WITH task_boundaries AS (
    -- Each start_time adds 1 to the count of concurrent tasks
    SELECT 
        employee_id,
        start_time AS time_point,
        1 AS value
    FROM 
        Tasks
    
    UNION ALL
    
    -- Each end_time subtracts 1 from the count of concurrent tasks
    SELECT 
        employee_id,
        end_time AS time_point,
        -1 AS value
    FROM 
        Tasks
),

-- Step 2: Calculate concurrent tasks at each time point
concurrent_tasks AS (
    SELECT 
        employee_id,
        time_point,
        SUM(value) OVER (
            PARTITION BY employee_id 
            ORDER BY time_point
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS concurrent_count
    FROM 
        task_boundaries
),

-- Step 3: Find maximum concurrent tasks for each employee
max_concurrent AS (
    SELECT 
        employee_id,
        MAX(concurrent_count) AS max_concurrent_tasks
    FROM 
        concurrent_tasks
    GROUP BY 
        employee_id
),

-- Step 4: Calculate non-overlapping task duration
task_duration AS (
    SELECT 
        t1.employee_id,
        t1.task_id,
        t1.start_time,
        t1.end_time,
        TIMESTAMPDIFF(MINUTE, t1.start_time, t1.end_time) AS duration_minutes,
        SUM(
            CASE 
                WHEN (t2.start_time < t1.end_time AND t2.end_time > t1.start_time AND t2.task_id <> t1.task_id)
                THEN 
                    TIMESTAMPDIFF(
                        MINUTE, 
                        GREATEST(t1.start_time, t2.start_time),
                        LEAST(t1.end_time, t2.end_time)
                    )
                ELSE 0
            END
        ) / 2 AS overlap_minutes
    FROM 
        Tasks t1
    LEFT JOIN 
        Tasks t2 
        ON t1.employee_id = t2.employee_id 
        AND t1.task_id <> t2.task_id
        AND t2.start_time < t1.end_time 
        AND t2.end_time > t1.start_time
    GROUP BY 
        t1.employee_id, t1.task_id, t1.start_time, t1.end_time
),

-- Step 5: Sum up durations for each employee
total_duration AS (
    SELECT 
        employee_id,
        FLOOR(SUM(duration_minutes - overlap_minutes) / 60) AS total_task_hours
    FROM 
        task_duration
    GROUP BY 
        employee_id
)

-- Step 6: Final result
SELECT 
    t.employee_id,
    t.total_task_hours,
    m.max_concurrent_tasks
FROM 
    total_duration t
JOIN 
    max_concurrent m ON t.employee_id = m.employee_id
ORDER BY 
    t.employee_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
