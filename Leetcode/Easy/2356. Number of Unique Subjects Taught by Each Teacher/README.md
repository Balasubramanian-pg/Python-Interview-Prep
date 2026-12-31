---
Difficulty: Easy
Date: 2025-07-29
---

# 2356. Number of Unique Subjects Taught by Each Teacher

## Problem

Calculate the number of **unique subjects** each teacher teaches across all departments.

**Table:**
- **`Teacher`**: `teacher_id` (`int`), `subject_id` (`int`), `dept_id` (`int`) — PK `(subject_id, dept_id)`

**Output:**
Return `teacher_id` and `cnt` in any order.

## Solution

### Approach

Group `Teacher` by `teacher_id` and count distinct `subject_id` values.

### Reference SQL Solution

```sql
SELECT
    teacher_id,
    COUNT(DISTINCT subject_id) AS cnt
FROM Teacher
GROUP BY teacher_id;
```

### Edge Cases & Review Notes

- A teacher can teach the same subject in multiple departments, so `COUNT(DISTINCT subject_id)` is required.
- Result ordering is not constrained.
