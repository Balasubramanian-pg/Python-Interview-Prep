---
Difficulty: Medium
Date: 2025-07-29
---

# 3611. Find Overbooked Employees

## Problem

Find employees who are **meeting-heavy** — spending strictly more than **20 hours** (> 50% of a 40-hour work week) in meetings during a week (Monday–Sunday) — for **at least 2 weeks**.

**Tables:**

- **`employees`**: `employee_id` (`int`, PK), `employee_name` (`varchar`), `department` (`varchar`)
- **`meetings`**: `meeting_id` (`int`, PK), `employee_id` (`int`), `meeting_date` (`date`), `meeting_type` (`varchar`), `duration_hours` (`decimal`)

**Output:**
Return `employee_id`, `employee_name`, `department`, and `meeting_heavy_weeks`, ordered by `meeting_heavy_weeks DESC`, `employee_name ASC`.

## Solution

### Approach

Aggregate `duration_hours` by employee and ISO week (`YEARWEEK(meeting_date, 1)` for Monday–Sunday), filter weeks > 20 hours, and count meeting-heavy weeks `>= 2`.

### Reference SQL Solution

```sql
WITH WeeklyMeetings AS (
    SELECT
        employee_id,
        YEARWEEK(meeting_date, 1) AS yr_wk,
        SUM(duration_hours) AS total_hours
    FROM meetings
    GROUP BY employee_id, yr_wk
    HAVING SUM(duration_hours) > 20
)
SELECT
    e.employee_id,
    e.employee_name,
    e.department,
    COUNT(*) AS meeting_heavy_weeks
FROM WeeklyMeetings wm
JOIN employees e
  ON wm.employee_id = e.employee_id
GROUP BY e.employee_id, e.employee_name, e.department
HAVING COUNT(*) >= 2
ORDER BY meeting_heavy_weeks DESC, e.employee_name ASC;
```

### Edge Cases & Review Notes

- Use mode `1` in `YEARWEEK(date, 1)` so weeks run Monday–Sunday.
- Strictly greater than `20` hours qualifies a week as meeting-heavy.
