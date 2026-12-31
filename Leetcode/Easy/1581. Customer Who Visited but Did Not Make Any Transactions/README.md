---
Difficulty: Easy
Date: 2025-07-29
---

# 1581. Customer Who Visited but Did Not Make Any Transactions

## Finding Customers Who Visited Without Making Transactions

To solve this problem, I need to identify customers who visited the mall but didn't make any transactions, and count how many such visits they had.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    v.customer_id,
    COUNT(v.visit_id) AS count_no_trans
FROM
    Visits v
LEFT JOIN
    Transactions t ON v.visit_id = t.visit_id
WHERE
    t.transaction_id IS NULL
GROUP BY
    v.customer_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
