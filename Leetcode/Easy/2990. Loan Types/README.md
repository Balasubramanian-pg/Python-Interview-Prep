---
Difficulty: Easy
Date: 2025-07-29
---

# 2990. Loan Types

Status: Not started
Difficulty: Easy
Category: Conditional Select
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/loan-types
**Description**

Table: `Loans`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    user_id
FROM Loans
GROUP BY user_id
HAVING
    -- Check if the user has at least one 'Refinance' loan
    SUM(CASE WHEN loan_type = 'Refinance' THEN 1 ELSE 0 END) > 0
    AND
    -- Check if the user has at least one 'Mortgage' loan
    SUM(CASE WHEN loan_type = 'Mortgage' THEN 1 ELSE 0 END) > 0;
-- This filters the user groups. Only users who have recorded both a 'Refinance' AND a 'Mortgage' loan are kept.
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
