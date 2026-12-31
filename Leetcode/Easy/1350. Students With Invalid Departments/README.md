---
Difficulty: Easy
Date: 2025-07-29
---

# 1350. Students With Invalid Departments

## Problem Summary

We need to identify students who are enrolled in departments that don't exist in the Departments table.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT s.id, s.name
FROM
    Students AS s
    LEFT JOIN Departments AS d ON s.department_id = d.id
WHERE d.id IS NULL;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
