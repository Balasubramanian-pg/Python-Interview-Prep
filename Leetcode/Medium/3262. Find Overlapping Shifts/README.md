---
Difficulty: Medium
Date: 2025-07-29
---

# 3262. Find Overlapping Shifts

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Group BY
  - Left Outer Join
Question Link: https://leetcode.com/problems/find-overlapping-shifts
**Description**

Table: `EmployeeShifts`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH OverlappingShifts AS (
    SELECT
        t1.employee_id,
        t1.start_time AS shift1_start,
        t1.end_time AS shift1_end,
        t2.start_time AS shift2_start,
        t2.end_time AS shift2_end
    FROM
        EmployeeShifts t1
    JOIN
        EmployeeShifts t2
    ON
        t1.employee_id = t2.employee_id
        AND t1.start_time < t2.start_time
        AND t1.end_time > t2.start_time
)
SELECT
    employee_id,
    COUNT(*) AS overlapping_shifts
FROM
    OverlappingShifts
GROUP BY
    employee_id
ORDER BY
    employee_id ASC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
