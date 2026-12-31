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

### Reference SQL Solution

```sql
WITH Ordered AS (
    SELECT
        session_id,
        student_id,
        subject,
        session_date,
        hours_studied,
        ROW_NUMBER() OVER (PARTITION BY student_id ORDER BY session_date) AS rn,
        DATEDIFF(
            session_date,
            LAG(session_date) OVER (PARTITION BY student_id ORDER BY session_date)
        ) AS gap
    FROM study_sessions
),
Stats AS (
    SELECT
        student_id,
        COUNT(*) AS total_sessions,
        COUNT(DISTINCT subject) AS cycle_length,
        SUM(hours_studied) AS total_study_hours,
        MAX(gap) AS max_gap
    FROM Ordered
    GROUP BY student_id
    HAVING COUNT(DISTINCT subject) >= 3
       AND COUNT(*) >= 2 * COUNT(DISTINCT subject)
       AND COALESCE(MAX(gap), 0) <= 2
),
CycleCheck AS (
    SELECT
        o.student_id,
        s.cycle_length,
        s.total_study_hours,
        SUM(CASE WHEN o2.subject IS NOT NULL AND o.subject != o2.subject THEN 1 ELSE 0 END) AS mismatches
    FROM Ordered o
    JOIN Stats s
      ON o.student_id = s.student_id
    LEFT JOIN Ordered o2
      ON o.student_id = o2.student_id
     AND o2.rn = o.rn - s.cycle_length
    GROUP BY o.student_id, s.cycle_length, s.total_study_hours
    HAVING mismatches = 0
)
SELECT
    st.student_id,
    st.student_name,
    st.major,
    cc.cycle_length,
    cc.total_study_hours
FROM CycleCheck cc
JOIN students st
  ON cc.student_id = st.student_id
ORDER BY cc.cycle_length DESC, cc.total_study_hours DESC;
```

### Edge Cases & Review Notes

- Verify **both** gap constraints (`<= 2` days) and exact cyclic repetition (`subject[i] = subject[i - cycle_length]`).
- Require `cycle_length >= 3` and at least `2` complete cycles (`total_sessions >= 2 * cycle_length`).
