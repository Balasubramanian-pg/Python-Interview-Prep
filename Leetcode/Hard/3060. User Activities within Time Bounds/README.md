---
Difficulty: Hard
Date: 2025-07-29
---

# 3060. User Activities within Time Bounds

Status: Not started
Difficulty: Hard
Category: Join
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/user-activities-within-time-bounds
**Description**

Table: `Sessions`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT s1.user_id
FROM Sessions s1
JOIN Sessions s2
    ON s1.user_id = s2.user_id
    AND s1.session_type = s2.session_type
    AND TIMESTAMPDIFF(HOUR, s1.session_end, s2.session_start) <= 12
    AND s1.session_id < s2.session_id
ORDER BY s1.user_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
