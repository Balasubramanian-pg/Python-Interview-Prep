---
Difficulty: Medium
Date: 2025-07-29
---

# 3626. Find Stores with Inventory Imbalance

## Problem

Find stores that carry **at least 3 different products** where the **most expensive product** has a strictly lower `quantity` in stock than the **cheapest product**. Calculate `imbalance_ratio = cheapest_quantity / most_expensive_quantity`, rounded to **2 decimal places**.

**Tables:**

- **`stores`**: `store_id` (`int`, PK), `store_name` (`varchar`), `location` (`varchar`)
- **`inventory`**: `inventory_id` (`int`, PK), `store_id` (`int`), `product_name` (`varchar`), `quantity` (`int`), `price` (`decimal`)

**Output:**
Return `store_id`, `store_name`, `location`, `most_exp_product`, `cheapest_product`, and `imbalance_ratio`, ordered by `imbalance_ratio DESC`, `store_name ASC`.

## Solution

### Approach

Rank each store's inventory by price ascending (cheapest) and descending (most expensive), verify the store has at least 3 products, and filter where `most_exp_qty < cheapest_qty`.
