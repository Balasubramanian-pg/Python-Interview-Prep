---
Difficulty: Hard
Date: 2025-07-29
---

# 2701. Consecutive Transactions with Increasing Amounts

Status: Not started
Difficulty: Easy
Question Link: https://leetcode.com/problems/consecutive-transactions-with-increasing-amounts
**Description**

Table: `Transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CustomerTransactions AS (
    SELECT
        customer_id,
        transaction_date,
        amount,
        LAG(transaction_date, 1) OVER (PARTITION BY customer_id ORDER BY transaction_date) as prev_date,
        LAG(amount, 1) OVER (PARTITION BY customer_id ORDER BY transaction_date) as prev_amount
    FROM Transactions
),
ConsecutiveFlags AS (
    SELECT
        customer_id,
        transaction_date,
        amount,
        -- This flag is 1 if the current transaction does NOT continue the consecutive increasing pattern from the previous one.
        -- It's 0 if it *does* continue the pattern.
        CASE
            -- Check if it's NOT the first row for the customer (prev_date IS NOT NULL) AND
            -- the current date is NOT exactly one day after the previous date OR
            -- the current amount is NOT strictly greater than the previous amount.
            WHEN prev_date IS NOT NULL
                 AND (transaction_date <> prev_date + INTERVAL '1 day' OR amount <= prev_amount)
            THEN 1 -- This row breaks or doesn't continue the sequence
            ELSE 0 -- This row continues the sequence (or is the first row for the customer)
        END AS is_break
    FROM CustomerTransactions
)
-- The ConsecutiveFlags CTE identifies where a potential consecutive increasing sequence is broken.
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
