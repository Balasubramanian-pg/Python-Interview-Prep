---
Difficulty: Medium
Date: 2025-07-29
---

# 1988. Find Cutoff Score for Each School

## Problem Understanding

This problem asks us to:

1. Find the minimum score requirement for each school
2. This score must be from the Exam table
3. Every student meeting the requirement must be able to fit within the school's capacity
4. The score should maximize the number of potential students that can apply
5. If multiple scores satisfy these conditions, choose the smallest one
6. If it's impossible to determine the score, report -1

Let's build our solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH PotentiallyInvalid AS (
    SELECT s.school_id
    FROM Schools s
    WHERE NOT EXISTS (
        SELECT 1 FROM Exam e WHERE e.student_count <= s.capacity
    )
    OR (
        SELECT MIN(student_count) FROM Exam
    ) > s.capacity
),
ValidScores AS (
    SELECT
        s.school_id,
        e.score,
        e.student_count
    FROM Schools s
    CROSS JOIN Exam e
    WHERE e.student_count <= s.capacity
    AND s.school_id NOT IN (SELECT school_id FROM PotentiallyInvalid)
),
MaxStudents AS (
    SELECT
        school_id,
        MAX(student_count) AS max_students
    FROM ValidScores
    GROUP BY school_id
),
MinScores AS (
    SELECT
        v.school_id,
        MIN(v.score) AS score
    FROM ValidScores v
    JOIN MaxStudents m ON v.school_id = m.school_id AND v.student_count = m.max_students
    GROUP BY v.school_id
)
SELECT
    s.school_id,
    COALESCE(ms.score, -1) AS score
FROM Schools s
LEFT JOIN MinScores ms ON s.school_id = ms.school_id
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
