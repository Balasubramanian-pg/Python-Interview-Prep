---
Difficulty: Easy
Date: 2025-07-29
---

# 3172. Second Day Verification

Status: Not started
Difficulty: Easy
Pattern Group: Time Intelligence Questions
Category: Join
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/second-day-verification
**Description**

Table: `emails`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    e.user_id
FROM
    emails e
JOIN
    texts t ON e.email_id = t.email_id
WHERE
    t.signup_action = 'Verified'
    AND DATEDIFF(t.action_date, e.signup_date) = 1
ORDER BY
    e.user_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
