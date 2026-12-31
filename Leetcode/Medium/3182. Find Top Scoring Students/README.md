---
Difficulty: Medium
Date: 2025-07-29
---

# 3182. Find Top Scoring Students

Status: Not started
Difficulty: Intermediate
Category: Multiple Joins
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/find-top-scoring-students
**Description**

Table: `students`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CourseCounts AS (
    SELECT
        s.major,
        COUNT(DISTINCT c.course_id) AS total_courses
    FROM
        students s
    JOIN
        courses c ON s.major = c.major
    GROUP BY
        s.major
),
StudentCourses AS (
    SELECT
        s.student_id,
        s.major,
        COUNT(DISTINCT e.course_id) AS courses_taken
    FROM
        students s
    JOIN
        enrollments e ON s.student_id = e.student_id
    JOIN
        courses c ON e.course_id = c.course_id
    WHERE
        c.major = s.major
    GROUP BY
        s.student_id, s.major
),
StudentGrades AS (
    SELECT
        s.student_id,
        COUNT(DISTINCT e.course_id) AS courses_taken_with_A
    FROM
        students s
    JOIN
        enrollments e ON s.student_id = e.student_id
    JOIN
        courses c ON e.course_id = c.course_id
    WHERE
        c.major = s.major
        AND e.grade = 'A'
    GROUP BY
        s.student_id
)
SELECT
    sc.student_id
FROM
    StudentCourses sc
JOIN
    CourseCounts cc ON sc.major = cc.major
JOIN
    StudentGrades sg ON sc.student_id = sg.student_id
WHERE
    sc.courses_taken = cc.total_courses
    AND sc.courses_taken = sg.courses_taken_with_A
ORDER BY
    sc.student_id;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Confirm tie-breaker sort columns and directions match the specification.
