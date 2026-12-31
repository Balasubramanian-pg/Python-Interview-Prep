---
Difficulty: Easy
Date: 2025-07-29
---

# 183. Customers Who Never Order

## Finding Customers Who Never Ordered

To solve this problem, I need to identify customers who have never placed any orders. This requires comparing the Customers table with the Orders table to find customers whose IDs don't appear in the Orders table.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT c.name AS Customers
FROM Customers c
LEFT JOIN Orders o ON c.id = o.customerId
WHERE o.id IS NULL;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
