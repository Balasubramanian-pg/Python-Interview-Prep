---
Difficulty: Easy
Date: 2025-07-29
---

# 2885. Rename Columns

## Problem

Given a pandas `DataFrame` named `students`, rename its columns as follows:
- `id` → `student_id`
- `first` → `first_name`
- `last` → `last_name`
- `age` → `age_in_years`

## Solution

### Approach

Pass an explicit mapping dict to `students.rename(columns={...})`.
