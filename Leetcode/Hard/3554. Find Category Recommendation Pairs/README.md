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

### Reference SQL Solution

```sql
WITH UserCategories AS (
    SELECT DISTINCT
        pp.user_id,
        pi.category
    FROM ProductPurchases pp
    JOIN ProductInfo pi
      ON pp.product_id = pi.product_id
)
SELECT
    c1.category AS category1,
    c2.category AS category2,
    COUNT(DISTINCT c1.user_id) AS customer_count
FROM UserCategories c1
JOIN UserCategories c2
  ON c1.user_id = c2.user_id
 AND c1.category < c2.category
GROUP BY c1.category, c2.category
HAVING COUNT(DISTINCT c1.user_id) >= 3
ORDER BY customer_count DESC, category1 ASC, category2 ASC;
```

### Edge Cases & Review Notes

- Deduplicating `(user_id, category)` first avoids over-counting when a user buys multiple products in the same category.
- Use `c1.category < c2.category` for lexicographical pair ordering.
