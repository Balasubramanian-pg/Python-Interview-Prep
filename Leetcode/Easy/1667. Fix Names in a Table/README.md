---
Difficulty: Easy
Date: 2025-07-29
---

# 1667. Fix Names in a Table

Status: Not started
Difficulty: Easy
Pattern Group: Where There is only One Table
Category: Conditional Select
Sub Category:
  - Concatenate
Question Link: https://leetcode.com/problems/fix-names-in-a-table/
Date: 2025-06-30
Table: `Users`

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    user_id,
    CONCAT(
        UPPER(LEFT(name, 1)),
        LOWER(SUBSTRING(name, 2))
    ) AS name
FROM
    Users
ORDER BY
    user_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
