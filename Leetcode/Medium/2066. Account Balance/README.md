---
Difficulty: Medium
Date: 2025-07-29
---

# 2066. Account Balance

## Problem Understanding

In plain English, we need to:

1. Calculate the running balance for each account after each transaction
2. For deposits, we add to the balance
3. For withdrawals, we subtract from the balance
4. Return results sorted by account_id and then by day
5. The starting balance is 0 for all accounts

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    account_id,
    day,
    SUM(CASE
        WHEN type = 'Deposit' THEN amount
        WHEN type = 'Withdraw' THEN -amount
    END) OVER (
        PARTITION BY account_id
        ORDER BY day
    ) AS balance
FROM Transactions
ORDER BY account_id, day;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
