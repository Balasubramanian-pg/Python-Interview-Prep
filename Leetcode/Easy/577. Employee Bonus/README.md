---
Difficulty: Easy
Date: 2025-07-29
---

# 577. Employee Bonus

Status: Not started
Difficulty: Easy
Category: Join
Question Link: https://leetcode.com/problems/employee-bonus/
Table: `Employee`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b ON e.empId = b.empId
WHERE b.bonus < 1000 OR b.bonus IS NULL;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
