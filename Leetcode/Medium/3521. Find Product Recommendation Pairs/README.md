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

*Solution coming soon.*
