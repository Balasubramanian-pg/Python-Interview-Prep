---
Difficulty: Medium
Date: 2025-07-29
---

# 1112. Highest Grade For Each Student

## Problem Analysis: Breaking Down the Requirements

We need to:

1. Find the highest grade for each student
2. If two courses have the same (highest) grade, select the one with the lower course_id
3. Return student_id, course_id, and grade ordered by student_id

This is essentially a "group by with top N per group" problem, which is a common SQL pattern with several solution strategies.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
