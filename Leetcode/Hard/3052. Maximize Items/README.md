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
