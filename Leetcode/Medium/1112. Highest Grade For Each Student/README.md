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

### Reference SQL Solution

```sql
WITH MaxGrades AS (
    -- Step 1: Find maximum grade for each student
    SELECT student_id, MAX(grade) AS max_grade
    FROM Enrollments
    GROUP BY student_id
),
EligibleCourses AS (
    -- Step 2: Get all courses that match the max grade for each student
    SELECT e.student_id, e.course_id, e.grade,
           ROW_NUMBER() OVER(PARTITION BY e.student_id
                            ORDER BY e.course_id) AS row_num
    FROM Enrollments e
    JOIN MaxGrades m ON e.student_id = m.student_id AND e.grade = m.max_grade
)
-- Step 3: Select the course with lowest ID for each student
SELECT student_id, course_id, grade
FROM EligibleCourses
WHERE row_num = 1
ORDER BY student_id;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
