---
Difficulty: Medium
Date: 2025-07-29
---

# 1843. Suspicious Bank Accounts

## Problem Understanding

We need to identify suspicious bank accounts where:

1. The total income (sum of 'Creditor' transactions) exceeds the max_income
2. This happens for at least two consecutive months

Let's break this down step-by-step:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH monthly_income AS (
    SELECT
        account_id,
        EXTRACT(YEAR FROM day) AS year,
        EXTRACT(MONTH FROM day) AS month,
        SUM(CASE WHEN type = 'Creditor' THEN amount ELSE 0 END) AS monthly_income
    FROM Transactions
    GROUP BY account_id, EXTRACT(YEAR FROM day), EXTRACT(MONTH FROM day)
),
income_check AS (
    SELECT
        m.account_id,
        m.year,
        m.month,
        m.monthly_income,
        a.max_income,
        CASE WHEN m.monthly_income > a.max_income THEN 1 ELSE 0 END AS exceeds_max,
        (m.year * 12 + m.month) AS month_order
    FROM monthly_income m
    JOIN Accounts a ON m.account_id = a.account_id
),
consecutive_check AS (
    SELECT
        account_id,
        month_order,
        exceeds_max,
        month_order - ROW_NUMBER() OVER (PARTITION BY account_id, exceeds_max ORDER BY month_order) AS grp
    FROM income_check
    WHERE exceeds_max = 1
)
SELECT DISTINCT account_id
FROM consecutive_check
GROUP BY account_id, grp
HAVING COUNT(*) >= 2
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
