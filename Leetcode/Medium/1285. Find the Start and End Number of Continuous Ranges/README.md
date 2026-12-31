---
Difficulty: Medium
Date: 2025-07-29
---

# 1285. Find the Start and End Number of Continuous Ranges

## Problem Understanding

We need to find continuous ranges of log_id values in the Logs table. For example:

- If we have log_ids 1, 2, 3 - this is one continuous range (1-3)
- If we have log_ids 7, 8 - this is another continuous range (7-8)
- If we have a single log_id 10 - this is a range of just one number (10-10)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.
