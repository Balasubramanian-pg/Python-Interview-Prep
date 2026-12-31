---
Difficulty: Hard
Date: 2025-07-29
---

# 1767. Find the Subtasks That Did Not Execute

## Problem Summary

We need to find all subtasks that haven't been executed for each task. Each task is divided into subtasks numbered 1 to subtasks_count, and we need to report the task_id and subtask_id for all missing subtask executions.

Let's build the solution incrementally:

### Step 1: Generate all possible subtasks for each task

First, we need to create a list of all subtasks that should exist for each task. We'll use a recursive common table expression (CTE) to generate the sequence of numbers from 1 to subtasks_count for each task.

```SQL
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
    task_id,
    subtask_id
FROM
    all_subtasks;
```

Explanation: This recursive CTE starts with subtask_id = 1 for each task and recursively adds rows until it reaches subtasks_count. The result is a complete list of all task-subtask pairs that should exist.

### Step 2: Find the missing subtasks by using a LEFT JOIN with the Executed table

Now that we have all possible subtasks, we can use a LEFT JOIN with the Executed table to find the ones that haven't been executed.

```SQL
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
    e.task_id IS NULL;
```

Explanation: We join our generated list of all subtasks with the Executed table. The WHERE clause with `e.task_id IS NULL` filters for rows where the subtask wasn't found in the Executed table, meaning it wasn't executed.

## Solution

*Solution coming soon.*
