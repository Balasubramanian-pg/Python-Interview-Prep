---
Difficulty: Easy
Date: 2025-07-29
---

# 1251. Average Selling Price

## Calculating Average Selling Price for Each Product

To solve this problem, I need to calculate the average selling price for each product by:

1. Matching each sale to its correct price period
2. Calculating the total revenue (price × units) for each product
3. Dividing by the total units sold
4. Handling products with no sales by returning 0

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation.
