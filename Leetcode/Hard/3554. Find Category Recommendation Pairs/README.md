---
Difficulty: Hard
Date: 2025-07-29
---

# 3554. Find Category Recommendation Pairs

## Problem

Find all distinct category pairs (`category1 < category2`) where **at least 3 unique customers** have purchased products from **both** categories.

**Tables:**

- **`ProductPurchases`**: `user_id` (`int`), `product_id` (`int`), `quantity` (`int`) — unique key `(user_id, product_id)`
- **`ProductInfo`**: `product_id` (`int`, PK), `category` (`varchar`), `price` (`decimal`)

**Output:**
Return `category1`, `category2`, and `customer_count`, ordered by `customer_count DESC`, `category1 ASC`, `category2 ASC`.

## Solution

### Approach

First find each user's distinct purchased categories, then self-join on `user_id` with `category1 < category2`, group by category pair, and keep pairs with `>= 3` unique customers.
