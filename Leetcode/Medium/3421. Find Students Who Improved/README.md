---
Difficulty: Medium
Date: 2025-07-29
---

# 3421. Find Students Who Improved

## Problem Statement

The goal is to identify students who have shown improvement in their exam scores. A student is considered to have shown improvement if they meet both of the following conditions:

1. Have taken exams in the same subject on at least two different dates.
2. Their latest score in that subject is higher than their first score.

The result should be a table ordered by `student_id` and `subject` in ascending order, including the `first_score` and `latest_score`.

## Example

### Input

**Scores Table:**

| student_id | subject | score | exam_date  |
|------------|---------|-------|------------|
| 101        | Math    | 70    | 2023-01-15 |
| 101        | Math    | 85    | 2023-02-15 |
| 101        | Physics | 65    | 2023-01-15 |
| 101        | Physics | 60    | 2023-02-15 |
| 102        | Math    | 80    | 2023-01-15 |
| 102        | Math    | 85    | 2023-02-15 |
| 103        | Math    | 90    | 2023-01-15 |
| 104        | Physics | 75    | 2023-01-15 |
| 104        | Physics | 85    | 2023-02-15 |

### Output

| student_id | subject | first_score | latest_score |
|------------|---------|-------------|--------------|
| 101        | Math    | 70          | 85           |
| 102        | Math    | 80          | 85           |
| 104        | Physics | 75          | 85           |

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.
