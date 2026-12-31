---
Difficulty: Easy
Date: 2025-07-29
---

# 2853. Highest Salaries Difference

Status: Not started
Difficulty: Easy
Sub Category:
  - Case
  - MIN & MAX
Question Link: https://leetcode.com/problems/highest-salaries-difference
**Description**

Table: `Salaries`

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    -- Calculate the absolute difference between the two maximum salaries
    ABS(MAX(CASE WHEN department = 'Marketing' THEN salary END) - MAX(CASE WHEN department = 'Engineering' THEN salary END)) AS salary_difference
FROM Salaries;
-- This calculates the difference between the two max salaries and takes the absolute value.
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
