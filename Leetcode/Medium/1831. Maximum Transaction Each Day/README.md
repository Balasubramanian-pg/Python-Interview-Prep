---
Difficulty: Medium
Date: 2025-07-29
---

# 1831. Maximum Transaction Each Day

## Problem Understanding

The problem asks us to find transaction IDs that have the maximum amount for each day. If multiple transactions share the maximum amount on the same day, we should include all of them. The result should be ordered by transaction_id in ascending order.

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT t.transaction_id
FROM Transactions t
JOIN (
    SELECT DATE(day) AS transaction_date, MAX(amount) AS max_amount
    FROM Transactions
    GROUP BY DATE(day)
) max_by_day
ON DATE(t.day) = max_by_day.transaction_date AND t.amount = max_by_day.max_amount
ORDER BY t.transaction_id
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
