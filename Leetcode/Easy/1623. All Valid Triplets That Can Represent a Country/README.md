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

### Step 1: Start with a simple cross join of all three tables

```SQL
SELECT
    a.student_name AS member_A,
    b.student_name AS member_B,
    c.student_name AS member_C
FROM
    SchoolA a,
    SchoolB b,
    SchoolC c;
```

Explanation: This gets all possible combinations of students from the three schools. It creates a cartesian product, meaning every student from School A is paired with every student from School B and School C.

### Step 2: Add filters to ensure no students share the same name

```SQL
SELECT
    a.student_name AS member_A,
    b.student_name AS member_B,
    c.student_name AS member_C
FROM
    SchoolA a,
    SchoolB b,
    SchoolC c
WHERE
    a.student_name != b.student_name
    AND a.student_name != c.student_name
    AND b.student_name != c.student_name;
```

Explanation: We added WHERE conditions to ensure that no two students have the same name. We're comparing names between all pairs of schools.

### Step 3: Add additional filters to ensure no students share the same ID

```SQL
SELECT
    a.student_name AS member_A,
    b.student_name AS member_B,
    c.student_name AS member_C
FROM
    SchoolA a,
    SchoolB b,
    SchoolC c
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

Explanation: Now we've added additional conditions to ensure no two students have the same ID. Combined with our previous conditions, this ensures that both names and IDs are unique across all three selected students.

## Solution

*Solution coming soon.*
