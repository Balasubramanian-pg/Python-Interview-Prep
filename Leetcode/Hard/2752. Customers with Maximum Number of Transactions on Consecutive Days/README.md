---
Difficulty: Hard
Date: 2025-07-29
---

# 2752. Customers with Maximum Number of Transactions on Consecutive Days

Status: Not started
Difficulty: Hard
Category: Window Function
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/customers-with-maximum-number-of-transactions-on-consecutive-days
**Description**

Table: `Transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CustomerTransactions AS (
    SELECT
        customer_id,
        transaction_date,
        LAG(transaction_date, 1) OVER (PARTITION BY customer_id ORDER BY transaction_date) as prev_transaction_date
    FROM Transactions
),
ConsecutiveFlags AS (
    SELECT
        customer_id,
        transaction_date,
        CASE
            WHEN prev_transaction_date IS NULL
                 OR transaction_date <> prev_transaction_date + INTERVAL '1 day'
            THEN 1
            ELSE 0
        END AS is_new_block
    FROM CustomerTransactions
),
ConsecutiveGroups AS (
    SELECT
        customer_id,
        transaction_date,
        SUM(is_new_block) OVER (PARTITION BY customer_id ORDER BY transaction_date) as consecutive_group_id
    FROM ConsecutiveFlags
),
ConsecutiveLengths AS (
    SELECT
        customer_id,
        consecutive_group_id,
        COUNT(transaction_date) AS sequence_length
    FROM ConsecutiveGroups
    GROUP BY customer_id, consecutive_group_id
),
MaxConsecutiveLength AS (
    SELECT
        MAX(sequence_length) AS max_length
    FROM ConsecutiveLengths
)
SELECT DISTINCT
    cl.customer_id
FROM ConsecutiveLengths cl
JOIN MaxConsecutiveLength mcl ON cl.sequence_length = mcl.max_length
ORDER BY cl.customer_id ASC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
