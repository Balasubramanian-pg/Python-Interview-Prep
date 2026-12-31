---
Difficulty: Easy
Date: 2025-07-29
---

# 1484. Group Sold Products By The Date

## Grouping Products Sold by Date

To solve this problem, I need to:

1. Group products by their sell date
2. Count the number of distinct products sold each day
3. Create a comma-separated list of product names (sorted alphabetically) for each date
4. Order the results by sell date

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
