---
Difficulty: Medium
Date: 2025-07-29
---

# 1555. Bank Account Summary

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Case
  - Group BY
Question Link: https://leetcode.com/problems/bank-account-summary
**Description**

Table: `Users`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    u.user_id,
    u.user_name,
    u.credit + IFNULL(SUM(
        CASE
            WHEN u.user_id = t.paid_by THEN -t.amount
            WHEN u.user_id = t.paid_to THEN t.amount
            ELSE 0
        END
    ), 0) AS credit,
    CASE
        WHEN u.credit + IFNULL(SUM(
            CASE
                WHEN u.user_id = t.paid_by THEN -t.amount
                WHEN u.user_id = t.paid_to THEN t.amount
                ELSE 0
            END
        ), 0) < 0 THEN 'Yes'
        ELSE 'No'
    END AS credit_limit_breached
FROM
    Users u
LEFT JOIN
    Transactions t ON u.user_id = t.paid_by OR u.user_id = t.paid_to
GROUP BY
    u.user_id, u.user_name, u.credit
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
