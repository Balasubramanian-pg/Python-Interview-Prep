---
Difficulty: Easy
Date: 2025-07-29
---

# 1378. Replace Employee ID With The Unique Identifier

Status: Not started
Difficulty: Easy
Category: Join
Question Link: https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/
Table: `Employees`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT EU.unique_id, E.name
FROM Employees E
LEFT JOIN EmployeeUNI EU ON E.id = EU.id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
