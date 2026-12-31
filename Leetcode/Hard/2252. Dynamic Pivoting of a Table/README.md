---
Difficulty: Hard
Date: 2025-07-29
---

# 2252. Dynamic Pivoting of a Table

## Problem Understanding

This is a pivot table problem where we need to:

1. Transform rows into columns where each store becomes a column
2. Each product gets a single row with its price in each store
3. If a product is not sold in a store, the price should be null
4. Store columns should be sorted in lexicographical order

This is a more advanced SQL problem that requires dynamic SQL since we need to create columns based on the data in the table.

## Step 1: Identify the approach

```SQL
CREATE PROCEDURE PivotProducts()
BEGIN
    -- This is where our logic will go
END
```

Explanation: We start by creating the procedure as required. For a pivot operation in SQL, we'll typically use conditional aggregation or a dynamic SQL approach.

## Step 2: Using conditional aggregation with MAX and CASE

```SQL
CREATE PROCEDURE PivotProducts()
BEGIN
    SELECT product_id,
           MAX(CASE WHEN store = 'LC_Store' THEN price ELSE NULL END) AS LC_Store,
           MAX(CASE WHEN store = 'Nozama' THEN price ELSE NULL END) AS Nozama,
           MAX(CASE WHEN store = 'Shop' THEN price ELSE NULL END) AS Shop,
           MAX(CASE WHEN store = 'Souq' THEN price ELSE NULL END) AS Souq
    FROM Products
    GROUP BY product_id;
END
```

Explanation: This approach works if we know all the store names in advance. We use MAX with CASE expressions to pivot the data. The MAX function is used because each product-store combination is unique, so we're really just picking the single non-NULL value.

## Step 3: Using dynamic SQL for a more flexible solution

```SQL
CREATE PROCEDURE PivotProducts()
BEGIN
    -- Create a variable to hold our dynamic SQL statement
    SET @sql = NULL;

    -- Build the column list dynamically from the stores in the table
    SELECT GROUP_CONCAT(DISTINCT
           CONCAT('MAX(CASE WHEN store = ''', store, ''' THEN price ELSE NULL END) AS `', store, '`')
           ORDER BY store)
    INTO @sql
    FROM Products;

    -- Complete the SQL statement
    SET @sql = CONCAT('SELECT product_id, ', @sql, ' FROM Products GROUP BY product_id');

    -- Prepare and execute the statement
    PREPARE stmt FROM @sql;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END
```

Explanation: This dynamic SQL approach:

1. Builds a list of columns dynamically based on the stores in the table
2. Orders the stores lexicographically as required
3. Constructs a complete SQL statement with these dynamic columns
4. Prepares and executes this statement

## Solution

*Solution coming soon.*
