---
Difficulty: Medium
Date: 2025-07-29
---

# 1174. Immediate Food Delivery II

## Problem

A delivery is **immediate** if `order_date = customer_pref_delivery_date`; otherwise it is **scheduled**. A customer's **first order** is the order with the earliest `order_date`. Find the percentage of **immediate orders among all customers' first orders**, rounded to **2 decimal places**.

**Table:**
- **`Delivery`**: `delivery_id` (`int`, PK), `customer_id` (`int`), `order_date` (`date`), `customer_pref_delivery_date` (`date`)

**Output:**
Return `immediate_percentage`.

## Solution

### Approach

Filter `Delivery` to each customer's earliest `order_date` using a tuple subquery, then compute the percentage of immediate orders rounded to 2 decimal places.

### Reference SQL Solution

```sql
SELECT
    ROUND(
        100.0 * AVG(order_date = customer_pref_delivery_date),
        2
    ) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```

### Edge Cases & Review Notes

- Each customer has exactly one first order by problem definition.
- Multiply by `100.0` before rounding to avoid integer truncation in non-MySQL engines.
