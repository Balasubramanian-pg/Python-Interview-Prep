---
Difficulty: Medium
Date: 2025-07-29
---

# 2922. Market Analysis III

Status: Not started
Difficulty: Intermediate
Pattern Group: Conditional Aggregation
Category: CTE
Question Link: https://leetcode.com/problems/market-analysis-iii
**Description**

Table: `Users`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RelevantSales AS (
    SELECT
        o.seller_id,
        o.item_id
    FROM Orders o
    JOIN Items i ON o.item_id = i.item_id
    JOIN Users u ON o.seller_id = u.seller_id
    WHERE i.item_brand <> u.favorite_brand
),
SellerNonFavoriteCounts AS (
    SELECT
        seller_id,
        COUNT(DISTINCT item_id) AS num_items
    FROM RelevantSales
    GROUP BY seller_id
),
RankedSellers AS (
    SELECT
        seller_id,
        num_items,
        RANK() OVER (ORDER BY num_items DESC) as rnk
    FROM SellerNonFavoriteCounts
)
SELECT
    seller_id,
    num_items
FROM RankedSellers
WHERE rnk = 1
ORDER BY seller_id ASC;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
