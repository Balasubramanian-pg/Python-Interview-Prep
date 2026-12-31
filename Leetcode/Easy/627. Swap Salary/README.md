---
Difficulty: Easy
Date: 2025-07-29
---

# 627. Swap Salary

## Swapping Gender Values in Salary Table

To solve this problem, I need to update all 'f' values to 'm' and all 'm' values to 'f' in the sex column of the Salary table with a single UPDATE statement, without using temporary tables.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
UPDATE Salary
SET sex = CASE
            WHEN sex = 'f' THEN 'm'
            WHEN sex = 'm' THEN 'f'
          END;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
