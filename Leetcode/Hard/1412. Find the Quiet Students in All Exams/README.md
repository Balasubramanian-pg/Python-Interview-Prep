---
Difficulty: Hard
Date: 2025-07-29
---

# 1412. Find the Quiet Students in All Exams

Status: Not started
Difficulty: Hard
Category: Window Function
Question Link: https://leetcode.com/problems/find-the-quiet-students-in-all-exams
**Description**

Table: `Student`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH ExamRanks AS (
    SELECT
        e.exam_id,
        e.student_id,
        e.score,
        RANK() OVER(PARTITION BY e.exam_id ORDER BY e.score) AS lowest_rank,
        RANK() OVER(PARTITION BY e.exam_id ORDER BY e.score DESC) AS highest_rank
    FROM Exam e
)

SELECT
    s.student_id,
    s.student_name
FROM
    Student s
WHERE
    s.student_id IN (
        -- Students who took at least one exam
        SELECT DISTINCT student_id FROM Exam
    )
    AND s.student_id NOT IN (
        -- Students who scored highest in any exam
        SELECT DISTINCT student_id FROM ExamRanks WHERE highest_rank = 1
    )
    AND s.student_id NOT IN (
        -- Students who scored lowest in any exam
        SELECT DISTINCT student_id FROM ExamRanks WHERE lowest_rank = 1
    )
ORDER BY
    s.student_id;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
