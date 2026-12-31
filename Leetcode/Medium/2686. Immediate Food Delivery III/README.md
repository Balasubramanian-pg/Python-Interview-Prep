---
Difficulty: Medium
Date: 2025-07-29
---

# 2686. Immediate Food Delivery III

## Problem

For each `order_date`, calculate the percentage of **immediate orders** (`order_date = customer_pref_delivery_date`), rounded to **2 decimal places**.

**Table:**
- **`Delivery`**: `delivery_id` (`int`, PK), `customer_id` (`int`), `order_date` (`date`), `customer_pref_delivery_date` (`date`)

**Output:**
Return `order_date` and `immediate_percentage`, ordered by `order_date ASC`.

## Solution

### Approach

Group `Delivery` by `order_date`, compute the immediate order share with conditional `AVG`, multiply by `100`, round to 2 decimals, and sort ascending.

### Reference SQL Solution

```sql
SELECT
    order_date,
    ROUND(
        100.0 * AVG(CASE WHEN order_date = customer_pref_delivery_date THEN 1 ELSE 0 END),
        2
    ) AS immediate_percentage
FROM Delivery
GROUP BY order_date
ORDER BY order_date ASC;
```

### Edge Cases & Review Notes

- Ensure `order_date` is sorted in ascending order.
- Round after multiplying by `100.0`.
