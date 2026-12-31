---
Difficulty: Hard
Date: 2025-07-29
---

# 3188. Find Top Scoring Students II

Status: Not started
Difficulty: Hard
Question Link: https://leetcode.com/problems/find-top-scoring-students-ii
**Description**

Table: `students`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH MandatoryElective AS (
    SELECT
        s.student_id,
        s.major,
        COUNT(DISTINCT CASE WHEN c.mandatory = 'Yes' THEN e.course_id END) AS mandatory_courses,
        COUNT(DISTINCT CASE WHEN c.mandatory = 'No' THEN e.course_id END) AS elective_courses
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
MandatoryGrades AS (
    SELECT
        s.student_id,
        COUNT(DISTINCT e.course_id) AS mandatory_A
    FROM
        students s
    JOIN
        enrollments e ON s.student_id = e.student_id
    JOIN
        courses c ON e.course_id = c.course_id
    WHERE
        c.major = s.major
        AND c.mandatory = 'Yes'
        AND e.grade = 'A'
    GROUP BY
        s.student_id
),
ElectiveGrades AS (
    SELECT
        s.student_id,
        COUNT(DISTINCT e.course_id) AS elective_B_or_higher
    FROM
        students s
    JOIN
        enrollments e ON s.student_id = e.student_id
    JOIN
        courses c ON e.course_id = c.course_id
    WHERE
        c.major = s.major
        AND c.mandatory = 'No'
        AND e.grade >= 'B'
    GROUP BY
        s.student_id
),
AverageGPA AS (
    SELECT
        e.student_id,
        AVG(e.GPA) AS avg_gpa
    FROM
        enrollments e
    GROUP BY
        e.student_id
)
SELECT
    s.student_id
FROM
    students s
JOIN
    MandatoryElective me ON s.student_id = me.student_id
JOIN
    MandatoryGrades mg ON s.student_id = mg.student_id
JOIN
    ElectiveGrades eg ON s.student_id = eg.student_id
JOIN
    AverageGPA ag ON s.student_id = ag.student_id
JOIN
    (SELECT
         major,
         COUNT(DISTINCT course_id) AS total_mandatory
     FROM
         courses
     WHERE
         mandatory = 'Yes'
     GROUP BY
         major) mc ON s.major = mc.major
WHERE
    me.mandatory_courses = mc.total_mandatory
    AND me.elective_courses >= 2
    AND mg.mandatory_A = mc.total_mandatory
    AND eg.elective_B_or_higher >= me.elective_courses
    AND ag.avg_gpa >= 2.5
ORDER BY
    s.student_id;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Confirm tie-breaker sort columns and directions match the specification.
