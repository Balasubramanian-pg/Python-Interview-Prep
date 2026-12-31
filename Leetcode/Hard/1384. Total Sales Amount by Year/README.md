---
Difficulty: Hard
Date: 2025-07-29
---

# 1384. Total Sales Amount by Year

## Problem Analysis

We need to:

1. Match product IDs with product names
2. Break down sales periods into yearly components (2018-2020)
3. Calculate the total sales amount for each product in each year
4. Order results by product_id and report_year

## Key Challenge

The main complexity is handling sales periods that span across multiple years. For example, if a product is sold from December 2018 to January 2020, we need to split this into:

- Partial period in 2018 (Dec 1 - Dec 31)
- Full period in 2019 (Jan 1 - Dec 31)
- Partial period in 2020 (Jan 1 - Jan 1)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `UNION` to combine result sets, `ORDER BY` to match required output ordering.
