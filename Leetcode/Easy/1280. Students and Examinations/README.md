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
