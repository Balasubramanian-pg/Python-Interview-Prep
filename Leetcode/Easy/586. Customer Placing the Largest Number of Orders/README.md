---
Difficulty: Easy
Date: 2025-07-29
---

# 586. Customer Placing the Largest Number of Orders

## Finding Customer with Most Orders

To solve this problem, I need to identify the customer who has placed the most orders. The straightforward solution works when there's exactly one customer with the maximum orders, while the follow-up considers cases where multiple customers might tie for the highest order count.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH OrderCounts AS (
    SELECT
        customer_number,
        COUNT(*) AS num_orders
    FROM Orders
    GROUP BY customer_number
)
SELECT customer_number
FROM OrderCounts
WHERE num_orders = (SELECT MAX(num_orders) FROM OrderCounts);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
