---
Difficulty: Easy
Date: 2025-07-29
---

# 2886. Change Data Type

## Problem

Given a pandas `DataFrame` named `students` with columns `student_id`, `name`, `age`, and `grade` (stored as float), convert the `grade` column to integer (`int`) type and return the `DataFrame`.

## Solution

### Approach

Cast the `grade` column to integer using `.astype(int)`.
