---
Difficulty: Medium
Date: 2025-07-29
---

# 3220. Odd and Even Transactions

Status: Not started
Difficulty: Intermediate
Category: Conditional Select
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/odd-and-even-transactions
**Description**

Table: `transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH AllDates AS (
    SELECT DISTINCT transaction_date
    FROM transactions
),
TransactionSums AS (
    SELECT
        transaction_date,
        SUM(CASE WHEN MOD(transaction_id, 2) = 1 THEN amount ELSE 0 END) AS odd_sum,
        SUM(CASE WHEN MOD(transaction_id, 2) = 0 THEN amount ELSE 0 END) AS even_sum
    FROM
        transactions
    GROUP BY
        transaction_date
)
SELECT
    ad.transaction_date,
    COALESCE(ts.odd_sum, 0) AS odd_sum,
    COALESCE(ts.even_sum, 0) AS even_sum
FROM
    AllDates ad
LEFT JOIN
    TransactionSums ts
ON
    ad.transaction_date = ts.transaction_date
ORDER BY
    ad.transaction_date;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
