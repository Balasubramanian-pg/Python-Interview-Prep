---
Difficulty: Medium
Date: 2025-07-29
---

# 3118. Friday Purchase III

Status: Not started
Difficulty: Intermediate
Pattern Group: Time Intelligence Questions
Category: CTE
Sub Category:
  - Left Outer Join
  - Order BY
Question Link: https://leetcode.com/problems/friday-purchase-iii
**Description**

Table: `Purchases`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH fridays AS (
    SELECT '2023-11-03' AS friday_date, 1 AS week_of_month UNION ALL
    SELECT '2023-11-10' AS friday_date, 2 AS week_of_month UNION ALL
    SELECT '2023-11-17' AS friday_date, 3 AS week_of_month UNION ALL
    SELECT '2023-11-24' AS friday_date, 4 AS week_of_month
),
membership_fridays AS (
    SELECT 
        f.week_of_month,
        m.membership,
        f.friday_date
    FROM 
        (SELECT 'Premium' AS membership UNION ALL SELECT 'VIP') m
    CROSS JOIN 
        fridays f
),
friday_purchases AS (
    SELECT 
        u.membership,
        p.purchase_date,
        SUM(p.amount_spend) AS total_spend
    FROM 
        Purchases p
    JOIN 
        Users u ON p.user_id = u.user_id
    WHERE 
        u.membership IN ('Premium', 'VIP')
        AND p.purchase_date IN (
            SELECT friday_date FROM fridays
        )
    GROUP BY 
        u.membership, p.purchase_date
)

SELECT 
    mf.week_of_month,
    mf.membership,
    COALESCE(fp.total_spend, 0) AS total_amount
FROM 
    membership_fridays mf
LEFT JOIN 
    friday_purchases fp 
    ON mf.membership = fp.membership 
    AND mf.friday_date = fp.purchase_date
ORDER BY 
    mf.week_of_month, 
    mf.membership;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
