---
Difficulty: Medium
Date: 2025-07-29
---

# 1398. Customers Who Bought Products A and B but Not C

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Group BY
  - Having
Question Link: https://leetcode.com/problems/customers-who-bought-products-a-and-b-but-not-c
**Description**

Table: `Customers`

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT c.customer_id, c.customer_name
FROM Customers c
WHERE c.customer_id IN (
    -- Customers who bought product A
    SELECT customer_id FROM Orders WHERE product_name = 'A'
)
AND c.customer_id IN (
    -- Customers who bought product B
    SELECT customer_id FROM Orders WHERE product_name = 'B'
)
AND c.customer_id NOT IN (
    -- Customers who bought product C
    SELECT customer_id FROM Orders WHERE product_name = 'C'
)
ORDER BY c.customer_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
