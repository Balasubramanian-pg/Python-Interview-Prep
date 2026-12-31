---
Difficulty: Hard
Date: 2025-07-29
---

# 1767. Find the Subtasks That Did Not Execute

## Problem Summary

We need to find all subtasks that haven't been executed for each task. Each task is divided into subtasks numbered 1 to subtasks_count, and we need to report the task_id and subtask_id for all missing subtask executions.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE all_subtasks AS (
    SELECT
        task_id,
        1 AS subtask_id,
        subtasks_count
    FROM
        Tasks

    UNION ALL

    SELECT
        task_id,
        subtask_id + 1,
        subtasks_count
    FROM
        all_subtasks
    WHERE
        subtask_id < subtasks_count
)
SELECT
    a.task_id,
    a.subtask_id
FROM
    all_subtasks a
LEFT JOIN
    Executed e ON a.task_id = e.task_id AND a.subtask_id = e.subtask_id
WHERE
    e.task_id IS NULL
ORDER BY
    a.task_id, a.subtask_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
