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
