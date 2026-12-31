---
Difficulty: Easy
Date: 2025-07-29
---

# 1777. Product's Price for Each Store

## Problem Summary

We need to transform the data from a row-based format (where each row has a product_id, store, and price) to a column-based format (where each row has a product_id and columns for each store's price).

Let's build the solution incrementally:

### Step 1: Understand the PIVOT operation

This problem requires a pivot operation, where we transform rows into columns. In SQL, we can achieve this using conditional aggregation or the PIVOT function (in databases that support it).

### Step 2: Using conditional aggregation (works in most databases)

```SQL
SELECT
    product_id,
    MAX(CASE WHEN store = 'store1' THEN price END) AS store1,
    MAX(CASE WHEN store = 'store2' THEN price END) AS store2,
    MAX(CASE WHEN store = 'store3' THEN price END) AS store3
FROM
    Products
GROUP BY
    product_id;
```

Explanation: For each product_id, we use CASE statements to conditionally place the price in the appropriate column based on the store value. The MAX function is used to aggregate the values (since there's only one price per product per store, MAX just selects that value). We then group by product_id to get one row per product.

### Step 3: Alternative approach using PIVOT (for SQL Server)

```SQL
SELECT
    product_id,
    store1,
    store2,
    store3
FROM
    Products
PIVOT (
    MAX(price) FOR store IN (store1, store2, store3)
) AS pvt;
```

Explanation: If your database supports the PIVOT function (like SQL Server), you can use this more concise syntax. The PIVOT function rotates rows into columns, specifying store as the pivoting column and MAX(price) as the aggregation function.

## Solution

*Solution coming soon.*
