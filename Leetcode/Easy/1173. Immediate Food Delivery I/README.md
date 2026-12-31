---
Difficulty: Easy
Date: 2025-07-29
---

# 1173. Immediate Food Delivery I

## Problem

A delivery is **immediate** if `order_date = customer_pref_delivery_date`; otherwise it is **scheduled**. Find the percentage of immediate orders across the entire table, rounded to **2 decimal places**.

**Table:**
- **`Delivery`**: `delivery_id` (`int`, PK), `customer_id` (`int`), `order_date` (`date`), `customer_pref_delivery_date` (`date`)

**Output:**
Return `immediate_percentage`.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    ROUND(
        (SELECT COUNT(*) FROM Delivery WHERE order_date = customer_pref_delivery_date) /
        (SELECT COUNT(*) FROM Delivery) * 100,
        2
    ) AS immediate_percentage;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
