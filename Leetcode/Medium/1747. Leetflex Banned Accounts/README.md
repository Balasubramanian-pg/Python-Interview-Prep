---
Difficulty: Medium
Date: 2025-07-29
---

# 1747. Leetflex Banned Accounts

## Problem Summary

We need to find accounts that should be banned because they were logged in from two different IP addresses at the same time. This means we need to identify accounts where login/logout periods from different IP addresses overlap.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT
    l1.account_id,
    l1.ip_address AS ip1,
    l2.ip_address AS ip2,
    l1.login AS login1,
    l1.logout AS logout1,
    l2.login AS login2,
    l2.logout AS logout2
FROM
    LogInfo l1
JOIN
    LogInfo l2 ON l1.account_id = l2.account_id
WHERE
    l1.ip_address != l2.ip_address
    AND l1.login <= l2.logout
    AND l2.login <= l1.logout;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
