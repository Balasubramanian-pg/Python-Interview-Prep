---
Difficulty: Medium
Date: 2025-07-29
---

# 2986. Find Third Transaction

## Write your MySQL query statement below
WITH
    T AS (
        SELECT
            *,
            RANK() OVER (
                PARTITION BY user_id
                ORDER BY transaction_date
            ) AS rk,
            spend > (
                LAG(spend) OVER (
                    PARTITION BY user_id
                    ORDER BY transaction_date
                )
            )
            AND spend > (
                LAG(spend, 2) OVER (
                    PARTITION BY user_id
                    ORDER BY transaction_date
                )
            ) AS st
        FROM Transactions
    )
SELECT user_id, spend AS third_transaction_spend, transaction_date AS third_transaction_date
FROM T
WHERE rk = 3 AND st = 1;

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH T AS (
    SELECT
        *,
        RANK() OVER (
            PARTITION BY user_id
            ORDER BY transaction_date
        ) AS rk,
        -- Check if current spend is greater than the previous spend AND the spend two steps before
        spend > (
            LAG(spend, 1) OVER (
                PARTITION BY user_id
                ORDER BY transaction_date
            )
        )
        AND spend > (
            LAG(spend, 2) OVER (
                PARTITION BY user_id
                ORDER BY transaction_date
            )
        ) AS st -- This calculates the boolean flag
    FROM Transactions
)
-- The 'T' CTE now includes the 'st' column, which is 1 (true) if the current transaction's spend
-- is higher than BOTH the first and second preceding transactions' spend for that user, and 0 (false) otherwise.
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
