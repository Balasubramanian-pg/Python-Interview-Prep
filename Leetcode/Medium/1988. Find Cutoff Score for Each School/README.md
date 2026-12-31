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

## Step 1: Understand the relationship between scores and capacity

```SQL
SELECT
    school_id,
    capacity,
    e.score,
    e.student_count
FROM Schools s
CROSS JOIN Exam e
```

Explanation: We start by creating all possible combinations of schools and exam scores to evaluate each score against each school's capacity.

## Step 2: Filter for valid minimum score requirements

```SQL
SELECT
    s.school_id,
    e.score
FROM Schools s
CROSS JOIN Exam e
WHERE e.student_count <= s.capacity
```

Explanation: We filter to include only scores where the number of students at or above that score (student_count) is less than or equal to the school's capacity. This satisfies condition #1.

## Step 3: For each school, find the score that maximizes students

```SQL
WITH ValidScores AS (
    SELECT
        s.school_id,
        e.score,
        e.student_count
    FROM Schools s
    CROSS JOIN Exam e
    WHERE e.student_count <= s.capacity
)
SELECT
    v.school_id,
    MIN(v.score) AS score
FROM ValidScores v
JOIN (
    SELECT
        school_id,
        MAX(student_count) AS max_students
    FROM ValidScores
    GROUP BY school_id
) m ON v.school_id = m.school_id AND v.student_count = m.max_students
GROUP BY v.school_id
```

Explanation: For each school, we find the scores that allow the maximum number of students (maximizing condition #2), then choose the minimum such score (satisfying condition #5).

## Step 4: Handle schools with no valid score

```SQL
WITH ValidScores AS (
    SELECT
        s.school_id,
        e.score,
        e.student_count
    FROM Schools s
    CROSS JOIN Exam e
    WHERE e.student_count <= s.capacity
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

Explanation: We use a LEFT JOIN to include all schools, even those without a valid minimum score, and use COALESCE to report -1 for these schools.

## Step 5: Identifying edge cases (school 9 in the example)

For school 9 with capacity 9, we need to determine whether any score is valid. The lowest student_count in the Exam table is 10, which exceeds this school's capacity. Therefore, we need to refine our understanding of the problem.

Reading the explanation for school 9, we see "We do not have information about higher scores" - which suggests that for school 9, we should report -1 because we can't determine if there's a higher score with a student_count ≤ 9.

Let's adjust our final solution to account for this case.

## Solution

*Solution coming soon.*
