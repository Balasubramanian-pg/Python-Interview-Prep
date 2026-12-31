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
