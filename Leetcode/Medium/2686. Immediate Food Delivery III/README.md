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
