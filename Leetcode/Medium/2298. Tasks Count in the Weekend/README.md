---
Difficulty: Medium
Date: 2025-07-29
---

# 2298. Tasks Count in the Weekend

## Problem Understanding

This problem asks us to count tasks based on whether they were submitted on weekends (Saturday and Sunday) or working days (Monday through Friday). We need to:

1. Determine which day of the week each submission date falls on
2. Count tasks submitted on weekends
3. Count tasks submitted on working days

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    SUM(CASE WHEN DAYOFWEEK(submit_date) IN (1, 7) THEN 1 ELSE 0 END) AS weekend_cnt,
    SUM(CASE WHEN DAYOFWEEK(submit_date) NOT IN (1, 7) THEN 1 ELSE 0 END) AS working_cnt
FROM Tasks
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
