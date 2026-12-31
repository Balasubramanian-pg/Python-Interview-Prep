---
Difficulty: Hard
Date: 2025-07-29
---

# 1225. Report Contiguous Dates

Status: Not started
Difficulty: Hard
Category: Window Function
Sub Category:
  - Group BY
  - Rank()
Question Link: https://leetcode.com/problems/report-contiguous-dates
**Description**

Table: `Failed`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `UNION` to combine result sets.

### Reference SQL Solution

```sql
WITH T AS (
    SELECT fail_date AS dt, 'failed' AS st
    FROM Failed
    WHERE YEAR(fail_date) = 2019

    UNION ALL

    SELECT success_date AS dt, 'succeeded' AS st
    FROM Succeeded
    WHERE YEAR(success_date) = 2019
)
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
