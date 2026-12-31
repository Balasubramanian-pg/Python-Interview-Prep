---
Difficulty: Medium
Date: 2025-07-29
---

# 2346. Compute the Rank as a Percentage

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/compute-the-rank-as-a-percentage
**Description**

Table: `Students`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedStudents AS (
    SELECT
        student_id,
        department_id,
        DENSE_RANK() OVER (PARTITION BY department_id ORDER BY mark DESC) as student_rank
    FROM Students
),
DepartmentCounts AS (
    SELECT
        department_id,
        COUNT(*) as student_count
    FROM Students
    GROUP BY department_id
)
SELECT
    rs.student_id,
    rs.department_id,
    CASE
        WHEN dc.student_count = 1 THEN 0.0
        ELSE ROUND((rs.student_rank - 1) * 100.0 / (dc.student_count - 1), 2)
    END as percentage
FROM RankedStudents rs
JOIN DepartmentCounts dc ON rs.department_id = dc.department_id
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
