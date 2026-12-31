---
Difficulty: Easy
Date: 2025-07-29
---

# 1587. Bank Account Summary II

## Reporting Users with High Balances

To solve this problem, I need to calculate the current balance for each bank account by summing all transactions, then identify accounts with balances exceeding $10,000 along with their owners' names.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT
    u.name,
    SUM(t.amount) AS balance
FROM
    Users u
JOIN
    Transactions t ON u.account = t.account
GROUP BY
    u.account, u.name
HAVING
    SUM(t.amount) > 10000;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
