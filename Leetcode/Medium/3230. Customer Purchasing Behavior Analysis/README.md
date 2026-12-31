---
Difficulty: Medium
Date: 2025-07-29
---

# 3230. Customer Purchasing Behavior Analysis

Status: Not started
Difficulty: Intermediate
Category: Row Number()
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/customer-purchasing-behavior-analysis
**Description**

Table: `Transactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CustomerMetrics AS (
    SELECT
        t.customer_id,
        SUM(t.amount) AS total_amount,
        COUNT(t.transaction_id) AS transaction_count,
        COUNT(DISTINCT p.category) AS unique_categories
    FROM
        Transactions t
    JOIN
        Products p ON t.product_id = p.product_id
    GROUP BY
        t.customer_id
),
AvgTransaction AS (
    SELECT
        customer_id,
        ROUND(total_amount / transaction_count, 2) AS avg_transaction_amount
    FROM
        CustomerMetrics
),
TopCategory AS (
    SELECT
        t.customer_id,
        p.category AS top_category,
        ROW_NUMBER() OVER (
            PARTITION BY t.customer_id
            ORDER BY
                COUNT(t.transaction_id) DESC,
                MAX(t.transaction_date) DESC
        ) AS rn
    FROM
        Transactions t
    JOIN
        Products p ON t.product_id = p.product_id
    GROUP BY
        t.customer_id, p.category
),
LoyaltyScore AS (
    SELECT
        customer_id,
        ROUND((transaction_count * 10) + (total_amount / 100), 2) AS loyalty_score
    FROM
        CustomerMetrics
)
SELECT
    cm.customer_id,
    ROUND(cm.total_amount, 2) AS total_amount,
    cm.transaction_count,
    cm.unique_categories,
    at.avg_transaction_amount,
    tc.top_category,
    ls.loyalty_score
FROM
    CustomerMetrics cm
JOIN
    AvgTransaction at ON cm.customer_id = at.customer_id
LEFT JOIN
    TopCategory tc ON cm.customer_id = tc.customer_id AND tc.rn = 1
JOIN
    LoyaltyScore ls ON cm.customer_id = ls.customer_id
ORDER BY
    ls.loyalty_score DESC, cm.customer_id ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
