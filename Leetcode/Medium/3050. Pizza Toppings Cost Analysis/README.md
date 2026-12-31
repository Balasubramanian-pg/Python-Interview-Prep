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
