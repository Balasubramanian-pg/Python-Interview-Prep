---
Difficulty: Medium
Date: 2025-07-29
---

# 1205. Monthly Transactions II

## Problem Requirements

We need to calculate for each month and country:

1. Number of approved transactions
2. Total amount of approved transactions
3. Number of chargebacks
4. Total amount of chargebacks

An important note is that we should ignore rows where all these values are zero.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH MonthlyStats AS (
    [Part A] UNION ALL [Part B]
)
SELECT
    month, country,
    SUM(approved_count) AS approved_count,
    SUM(approved_amount) AS approved_amount,
    SUM(chargeback_count) AS chargeback_count,
    SUM(chargeback_amount) AS chargeback_amount
FROM MonthlyStats
GROUP BY month, country
HAVING SUM(approved_count) > 0
    OR SUM(approved_amount) > 0
    OR SUM(chargeback_count) > 0
    OR SUM(chargeback_amount) > 0
ORDER BY month, country
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
