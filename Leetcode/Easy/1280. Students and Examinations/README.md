---
Difficulty: Easy
Date: 2025-07-29
---

# 1280. Students and Examinations

## Finding Student Exam Attendance Counts

To solve this problem, I need to generate a report showing how many times each student attended each exam, including zeros for exams they didn't take. This requires:

1. Creating a complete grid of all students and all subjects
2. Counting exam attendances for each student-subject combination
3. Including students who didn't take any exams

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    s.student_id,
    s.student_name,
    sub.subject_name,
    COUNT(e.subject_name) AS attended_exams
FROM
    Students s
CROSS JOIN
    Subjects sub
LEFT JOIN
    Examinations e ON s.student_id = e.student_id AND sub.subject_name = e.subject_name
GROUP BY
    s.student_id, s.student_name, sub.subject_name
ORDER BY
    s.student_id, sub.subject_name;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
