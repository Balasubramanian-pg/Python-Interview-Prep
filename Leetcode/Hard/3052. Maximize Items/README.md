---
Difficulty: Hard
Date: 2025-07-29
---

# 3052. Maximize Items

### Problem Understanding (Plain English)

We are asked to calculate how many items can be stored in a 500,000 square feet warehouse by prioritizing:

1. As **many** `**prime_eligible**` **items as possible** first.
2. Then using the **remaining space for** `**not_prime**` **items**.

We need to return:

- The type of item (`prime_eligible`, `not_prime`)
- The total number of items that can be stored
- Sort the results by item count in descending order.


We'll solve this step-by-step.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH prime_items AS (
  SELECT square_footage
  FROM Inventory
  WHERE item_type = 'prime_eligible'
),
not_prime_items AS (
  SELECT square_footage
  FROM Inventory
  WHERE item_type = 'not_prime'
),
prime_stats AS (
  SELECT
    COUNT(*) AS item_count,
    SUM(square_footage) AS total_space
  FROM prime_items
),
max_prime_fit AS (
  SELECT
    FLOOR(500000 / total_space) AS combo_count
  FROM prime_stats
),
prime_total AS (
  SELECT
    'prime_eligible' AS item_type,
    combo_count * item_count AS item_count,
    combo_count * total_space AS used_space
  FROM max_prime_fit, prime_stats
),
not_prime_total AS (
  SELECT
    'not_prime' AS item_type,
    CASE
      WHEN SUM(square_footage) = 0 THEN 0
      ELSE FLOOR((500000 - used_space) / SUM(square_footage))
    END * COUNT(*) AS item_count
  FROM Inventory, prime_total
  WHERE item_type = 'not_prime'
)
SELECT item_type, item_count
FROM (
  SELECT item_type, item_count FROM prime_total
  UNION ALL
  SELECT item_type, item_count FROM not_prime_total
) AS final_result
ORDER BY item_count DESC
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
