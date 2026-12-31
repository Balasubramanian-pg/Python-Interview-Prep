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

### Reference SQL Solution

```sql
WITH Ranked AS (
    SELECT
        store_id,
        product_name,
        quantity,
        price,
        COUNT(*) OVER (PARTITION BY store_id) AS product_cnt,
        ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY price DESC) AS rn_exp,
        ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY price ASC) AS rn_cheap
    FROM inventory
),
Summary AS (
    SELECT
        store_id,
        MAX(product_cnt) AS product_cnt,
        MAX(CASE WHEN rn_exp = 1 THEN product_name END) AS most_exp_product,
        MAX(CASE WHEN rn_exp = 1 THEN quantity END) AS most_exp_qty,
        MAX(CASE WHEN rn_cheap = 1 THEN product_name END) AS cheapest_product,
        MAX(CASE WHEN rn_cheap = 1 THEN quantity END) AS cheapest_qty
    FROM Ranked
    GROUP BY store_id
)
SELECT
    s.store_id,
    s.store_name,
    s.location,
    sm.most_exp_product,
    sm.cheapest_product,
    ROUND(sm.cheapest_qty / sm.most_exp_qty, 2) AS imbalance_ratio
FROM Summary sm
JOIN stores s
  ON sm.store_id = s.store_id
WHERE sm.product_cnt >= 3
  AND sm.most_exp_qty < sm.cheapest_qty
ORDER BY imbalance_ratio DESC, s.store_name ASC;
```

### Edge Cases & Review Notes

- Check `product_cnt >= 3` before reporting a store.
- Guard against division by zero if `most_exp_qty` can be `0`.
