---
Difficulty: Easy
Date: 2025-07-29
---

# 1607. Sellers With No Sales

Status: Not started
Difficulty: Easy
Category: Conditional Select
Sub Category:
  - BETWEEN
  - Order BY
  - WHERE
Question Link: https://leetcode.com/problems/sellers-with-no-sales
**Description**

Table: `Customer`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT s.seller_name
FROM Seller s
LEFT JOIN (
    SELECT DISTINCT seller_id
    FROM Orders
    WHERE sale_date BETWEEN '2020-01-01' AND '2020-12-31'
) o ON s.seller_id = o.seller_id
WHERE o.seller_id IS NULL
ORDER BY s.seller_name;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
