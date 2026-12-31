---
Difficulty: Medium
Date: 2025-07-29
---

# 3204. Bitwise User Permissions Analysis

Status: Not started
Difficulty: Intermediate
Category: Conditional Select
Question Link: https://leetcode.com/problems/bitwise-user-permissions-analysis
**Description**

Table: `user_permissions`

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    (SELECT BIT_AND(permissions) FROM user_permissions) AS common_perms,
    (SELECT BIT_OR(permissions) FROM user_permissions) AS any_perms;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
