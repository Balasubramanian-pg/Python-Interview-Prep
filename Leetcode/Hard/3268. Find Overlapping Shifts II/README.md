---
Difficulty: Hard
Date: 2025-07-29
---

# 3268. Find Overlapping Shifts II

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/find-overlapping-shifts-ii
**Description**

Table: `EmployeeShifts`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH ShiftDates AS (
    SELECT
        employee_id,
        DATE(start_time) AS shift_date,
        start_time,
        end_time
    FROM
        EmployeeShifts
),
OverlappingShifts AS (
    SELECT
        a.employee_id,
        a.shift_date,
        a.start_time AS shift1_start,
        a.end_time AS shift1_end,
        b.start_time AS shift2_start,
        b.end_time AS shift2_end,
        CASE
            WHEN a.end_time > b.start_time AND a.start_time < b.end_time THEN 1
            ELSE 0
        END AS is_overlapping
    FROM
        ShiftDates a
    JOIN
        ShiftDates b
    ON
        a.employee_id = b.employee_id
        AND a.shift_date = b.shift_date
        AND a.start_time < b.start_time
),
MaxOverlaps AS (
    SELECT
        employee_id,
        shift_date,
        SUM(is_overlapping) AS overlapping_count
    FROM
        OverlappingShifts
    GROUP BY
        employee_id, shift_date
),
MaxOverlappingShifts AS (
    SELECT
        employee_id,
        MAX(overlapping_count) AS max_overlapping_shifts
    FROM
        MaxOverlaps
    GROUP BY
        employee_id
),
OverlapDurations AS (
    SELECT
        a.employee_id,
        a.shift_date,
        GREATEST(a.start_time, b.start_time) AS overlap_start,
        LEAST(a.end_time, b.end_time) AS overlap_end,
        TIMESTAMPDIFF(MINUTE, GREATEST(a.start_time, b.start_time), LEAST(a.end_time, b.end_time)) AS overlap_duration
    FROM
        ShiftDates a
    JOIN
        ShiftDates b
    ON
        a.employee_id = b.employee_id
        AND a.shift_date = b.shift_date
        AND a.end_time > b.start_time
        AND a.start_time < b.end_time
),
TotalOverlapDuration AS (
    SELECT
        employee_id,
        SUM(overlap_duration) AS total_overlap_duration
    FROM
        OverlapDurations
    GROUP BY
        employee_id
)
SELECT
    mos.employee_id,
    mos.max_overlapping_shifts,
    COALESCE(tod.total_overlap_duration, 0) AS total_overlap_duration
FROM
    MaxOverlappingShifts mos
LEFT JOIN
    TotalOverlapDuration tod ON mos.employee_id = tod.employee_id
ORDER BY
    mos.employee_id ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
