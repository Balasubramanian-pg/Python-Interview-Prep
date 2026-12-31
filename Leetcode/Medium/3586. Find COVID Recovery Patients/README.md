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

### Reference SQL Solution

```sql
WITH FirstPos AS (
    SELECT
        patient_id,
        MIN(test_date) AS first_pos_date
    FROM covid_tests
    WHERE result = 'Positive'
    GROUP BY patient_id
),
FirstNegAfter AS (
    SELECT
        fp.patient_id,
        fp.first_pos_date,
        MIN(ct.test_date) AS first_neg_date
    FROM FirstPos fp
    JOIN covid_tests ct
      ON fp.patient_id = ct.patient_id
     AND ct.result = 'Negative'
     AND ct.test_date > fp.first_pos_date
    GROUP BY fp.patient_id, fp.first_pos_date
)
SELECT
    p.patient_id,
    p.patient_name,
    p.age,
    DATEDIFF(fn.first_neg_date, fn.first_pos_date) AS recovery_time
FROM FirstNegAfter fn
JOIN patients p
  ON fn.patient_id = p.patient_id
ORDER BY recovery_time ASC, p.patient_name ASC;
```

### Edge Cases & Review Notes

- Ignore `'Negative'` tests that occur **before** the first positive test.
- Ignore `'Inconclusive'` tests automatically by filtering on exact result strings.
