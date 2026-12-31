---
Difficulty: Hard
Date: 2025-07-29
---

# 3617. Find Students with Study Spiral Pattern

## Problem

Find students following a **Study Spiral Pattern**:
- They study **at least 3 different subjects** in a repeating rotating sequence.
- The pattern repeats for **at least 2 complete cycles** (minimum 6 sessions).
- Consecutive sessions have **no gap larger than 2 days**.

Compute `cycle_length` (distinct subjects in the cycle) and `total_study_hours` across the pattern.

**Tables:**

- **`students`**: `student_id` (`int`, PK), `student_name` (`varchar`), `major` (`varchar`)
- **`study_sessions`**: `session_id` (`int`, PK), `student_id` (`int`), `subject` (`varchar`), `session_date` (`date`), `hours_studied` (`decimal`)

**Output:**
Return `student_id`, `student_name`, `major`, `cycle_length`, and `total_study_hours`, ordered by `cycle_length DESC`, `total_study_hours DESC`.

## Solution

### Approach

Use `LAG()` to check gaps `<= 2` days, verify total sessions `>= 6`, distinct subjects `>= 3`, at least 2 complete cycles (`COUNT >= 2 * cycle_length`), and that each session repeats the subject from `cycle_length` rows earlier.
