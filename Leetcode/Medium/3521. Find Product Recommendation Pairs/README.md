---
Difficulty: Medium
Date: 2025-07-29
---

# 3521. Find Product Recommendation Pairs

## Problem

Identify distinct pairs of products (`product1_id < product2_id`) that were purchased together by **at least 3 different customers**, along with each product's category and the number of customers who bought both.

**Tables:**

- **`ProductPurchases`**: `user_id` (`int`), `product_id` (`int`), `quantity` (`int`) — unique key `(user_id, product_id)`
- **`ProductInfo`**: `product_id` (`int`, PK), `category` (`varchar`), `price` (`decimal`)

**Output:**
Return `product1_id`, `product2_id`, `product1_category`, `product2_category`, and `customer_count`, ordered by `customer_count DESC`, `product1_id ASC`, `product2_id ASC`.

## Solution

### Approach

Self-join `ProductPurchases` on `user_id` with `p1.product_id < p2.product_id`, join `ProductInfo` twice for categories, filter `HAVING COUNT(DISTINCT p1.user_id) >= 3`, and order as required.

### Reference SQL Solution

```sql
SELECT
    p1.product_id AS product1_id,
    p2.product_id AS product2_id,
    pi1.category AS product1_category,
    pi2.category AS product2_category,
    COUNT(DISTINCT p1.user_id) AS customer_count
FROM ProductPurchases p1
JOIN ProductPurchases p2
  ON p1.user_id = p2.user_id
 AND p1.product_id < p2.product_id
JOIN ProductInfo pi1
  ON p1.product_id = pi1.product_id
JOIN ProductInfo pi2
  ON p2.product_id = pi2.product_id
GROUP BY p1.product_id, p2.product_id, pi1.category, pi2.category
HAVING COUNT(DISTINCT p1.user_id) >= 3
ORDER BY customer_count DESC, product1_id ASC, product2_id ASC;
```

### Edge Cases & Review Notes

- `p1.product_id < p2.product_id` avoids self-pairs and reversed duplicates.
- Order ties by `product1_id ASC, product2_id ASC`.
