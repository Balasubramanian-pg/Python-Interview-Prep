---
Difficulty: Easy
Date: 2025-07-29
---

# 1623. All Valid Triplets That Can Represent a Country

## Problem Summary

We need to find all valid triplets of students (one from each school) to represent a country in a competition where:

1. The three students must come from three different schools (A, B, and C)
2. No two students can share the same name
3. No two students can share the same ID

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT
    a.student_name AS member_A,
    b.student_name AS member_B,
    c.student_name AS member_C
FROM
    SchoolA a
    CROSS JOIN SchoolB b
    CROSS JOIN SchoolC c
WHERE
    -- No students share the same name
    a.student_name != b.student_name
    AND a.student_name != c.student_name
    AND b.student_name != c.student_name
    -- No students share the same ID
    AND a.student_id != b.student_id
    AND a.student_id != c.student_id
    AND b.student_id != c.student_id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
