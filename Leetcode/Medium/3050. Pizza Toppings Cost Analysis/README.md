---
Difficulty: Medium
Date: 2025-07-29
---

# 3050. Pizza Toppings Cost Analysis

Status: Not started
Difficulty: Intermediate
Question Link: https://leetcode.com/problems/pizza-toppings-cost-analysis
**Description**

Table: `Toppings`

## Solution

### Approach

Perform a 3-way self-join on `Toppings` enforcing alphabetical order `t1.topping_name < t2.topping_name < t3.topping_name`, sum costs rounded to 2 decimals, and sort appropriately.

### Reference SQL Solution

```sql
SELECT
    CONCAT(t1.topping_name, ',', t2.topping_name, ',', t3.topping_name) AS pizza,
    ROUND(t1.cost + t2.cost + t3.cost, 2) AS total_cost
FROM Toppings t1
JOIN Toppings t2
  ON t1.topping_name < t2.topping_name
JOIN Toppings t3
  ON t2.topping_name < t3.topping_name
ORDER BY total_cost DESC, pizza ASC;
```

### Edge Cases & Review Notes

- Strict `<` comparisons prevent duplicate combinations and ensure toppings inside each pizza are alphabetically sorted.
- Round `total_cost` to 2 decimal places.
