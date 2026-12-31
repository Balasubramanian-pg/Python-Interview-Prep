---
Difficulty: Medium
Date: 2025-07-29
---

# 1907. Count Salary Categories

## Problem

Count the number of bank accounts in each salary category, ensuring all three categories appear in the output (with `0` if empty):
- **`"Low Salary"`**: `income < 20000`
- **`"Average Salary"`**: `20000 <= income <= 50000`
- **`"High Salary"`**: `income > 50000`

**Table:**
- **`Accounts`**: `account_id` (`int`, PK), `income` (`int`)

**Output:**
Return `category` and `accounts_count`.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `UNION` to combine result sets.

### Reference SQL Solution

```sql
SELECT
    'Low Salary' AS category,
    SUM(CASE WHEN income < 20000 THEN 1 ELSE 0 END) AS accounts_count
FROM
    Accounts

UNION ALL

SELECT
    'Average Salary' AS category,
    SUM(CASE WHEN income BETWEEN 20000 AND 50000 THEN 1 ELSE 0 END) AS accounts_count
FROM
    Accounts

UNION ALL

SELECT
    'High Salary' AS category,
    SUM(CASE WHEN income > 50000 THEN 1 ELSE 0 END) AS accounts_count
FROM
    Accounts;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
