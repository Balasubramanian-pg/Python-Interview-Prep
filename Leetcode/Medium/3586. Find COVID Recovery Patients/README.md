---
Difficulty: Medium
Date: 2025-07-29
---

# 3586. Find COVID Recovery Patients

## Problem

Find patients who recovered from COVID: those with at least one `'Positive'` test followed by at least one `'Negative'` test on a later date. Compute `recovery_time` in days as the difference between the **first** positive test and the **first** negative test occurring after it (ignoring `'Inconclusive'` tests).

**Tables:**

- **`patients`**: `patient_id` (`int`, PK), `patient_name` (`varchar`), `age` (`int`)
- **`covid_tests`**: `test_id` (`int`, PK), `patient_id` (`int`), `test_date` (`date`), `result` (`varchar`)

**Output:**
Return `patient_id`, `patient_name`, `age`, and `recovery_time`, ordered by `recovery_time ASC`, `patient_name ASC`.

## Solution

### Approach

Find each patient's earliest `'Positive'` test date, then join to `'Negative'` tests strictly after it to get the earliest recovery date and day difference.
