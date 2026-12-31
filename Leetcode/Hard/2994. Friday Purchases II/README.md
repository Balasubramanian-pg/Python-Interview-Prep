---
Difficulty: Hard
Date: 2025-07-29
---

# 2994. Friday Purchases II

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
  - Recrusive CTE
Question Link: https://leetcode.com/problems/friday-purchases-ii
**Description**

Table: `Purchases`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH AllFridaysInNov AS (
    SELECT DATE '2023-11-03' AS friday_date, 1 AS week_of_month UNION ALL
    SELECT DATE '2023-11-10' AS friday_date, 2 AS week_of_month UNION ALL
    SELECT DATE '2023-11-17' AS friday_date, 3 AS week_of_month UNION ALL
    SELECT DATE '2023-11-24' AS friday_date, 4 AS week_of_month
),
FridayPurchasesTotal AS (
    SELECT
        purchase_date,
        SUM(amount_spend) AS total_amount
    FROM Purchases
    WHERE DAYOFWEEK(purchase_date) = 6 -- Assuming DAYOFWEEK returns 6 for Friday. Adjust for other SQL dialects if needed.
    GROUP BY purchase_date
)
SELECT
    af.week_of_month,
    af.friday_date AS purchase_date,
    COALESCE(fpt.total_amount, 0) AS total_amount
FROM AllFridaysInNov af
LEFT JOIN FridayPurchasesTotal fpt ON af.friday_date = fpt.purchase_date
ORDER BY af.week_of_month ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
