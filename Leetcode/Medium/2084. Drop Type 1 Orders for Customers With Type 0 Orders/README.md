---
Difficulty: Medium
Date: 2025-07-29
---

# 2084. Drop Type 1 Orders for Customers With Type 0 Orders

## Problem Understanding

In plain English, we need to:

1. Report all orders of type 0, regardless of customer
2. Report orders of type 1, but only if the customer has no orders of type 0
3. Essentially, for any customer who has at least one type 0 order, we ignore all their type 1 orders

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT order_id, customer_id, order_type
FROM Orders
WHERE order_type = 0
   OR (order_type = 1 AND customer_id NOT IN (
       SELECT customer_id
       FROM Orders
       WHERE order_type = 0
   ));
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
