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


## Step 1: Separate Prime and Non-Prime Items and Sort by Size

```SQL
SELECT item_type, square_footage
FROM Inventory
ORDER BY
  CASE WHEN item_type = 'prime_eligible' THEN 1 ELSE 2 END,
  square_footage
```

**Explanation:**

We first sort all items by item_type (`prime_eligible` first) and by smallest item size. Smaller items mean more fit into the warehouse.


## Step 2: Rank Items by Type and Order

```SQL
SELECT
  item_id,
  item_type,
  square_footage,
  ROW_NUMBER() OVER (
    PARTITION BY item_type
    ORDER BY square_footage
  ) AS rn
FROM Inventory
```

**Explanation:**

We assign a row number to each item within each type (prime and non-prime) in order of increasing square footage.

This step helps simulate combinations and makes further logic manageable, but to _actually solve the problem_ we need **aggregations** to simulate storing multiple sets of prime items.


## Step 3: Pre-Aggregate Prime and Not-Prime Item Combinations

```SQL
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


**Explanation of Steps:**

1. `prime_items` and `not_prime_items`: Split the table.
2. `prime_stats`: Count how many prime items and their total size.
3. `max_prime_fit`: Figure out how many full combinations of all prime items can fit.
4. `prime_total`: Multiply that count to get total prime items and total space used.
5. `not_prime_total`: Use remaining space to fit as many non-prime item sets as possible.
6. Combine and sort.

## Solution

*Solution coming soon.*
