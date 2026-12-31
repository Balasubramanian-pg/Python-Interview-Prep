---
Difficulty: Hard
Date: 2025-07-29
---

# 2253. Dynamic Unpivoting of a Table

## Problem Understanding

This is an unpivot problem - the opposite of the pivot problem we just solved. Now we need to:

1. Transform columns into rows where each store column becomes a row
2. Include only rows where the product has a non-null price in that store
3. The final result should have three columns: product_id, store, and price

Like the pivot problem, this requires dynamic SQL since we need to handle an unknown number of store columns.

## Step 1: Identify the approach

```SQL
CREATE PROCEDURE UnpivotProducts()
BEGIN
    -- This is where our logic will go
END
```

Explanation: We start by creating the procedure. For an unpivot operation, we'll need to use dynamic SQL to handle variable column names.

## Step 2: Understanding the UNPIVOT concept

```SQL
-- Conceptual unpivot (not valid syntax in MySQL)
SELECT product_id, store, price
FROM Products
UNPIVOT (
    price FOR store IN (LC_Store, Nozama, Shop, Souq)
) AS unpivoted
WHERE price IS NOT NULL
```

Explanation: This is a conceptual representation of what we want to achieve. However, MySQL doesn't have a direct UNPIVOT operator, so we need to implement it using other means.

## Step 3: Using dynamic SQL with UNION ALL

```SQL
CREATE PROCEDURE UnpivotProducts()
BEGIN
    -- Create a variable to hold our dynamic SQL statement
    SET @sql = NULL;

    -- Get all column names except product_id
    SELECT GROUP_CONCAT(
             CONCAT('SELECT product_id, ''', column_name, ''' AS store, `', column_name, '` AS price ',
                    'FROM Products WHERE `', column_name, '` IS NOT NULL')
             SEPARATOR ' UNION ALL ')
    INTO @sql
    FROM information_schema.columns
    WHERE table_schema = DATABASE()
      AND table_name = 'Products'
      AND column_name != 'product_id';

    -- Prepare and execute the statement
    PREPARE stmt FROM @sql;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END
```

Explanation: This dynamic SQL approach:

1. Gets all column names from the Products table except product_id
2. For each column, creates a SELECT statement that returns product_id, the column name as 'store', and the column value as 'price'
3. Combines these SELECT statements with UNION ALL
4. Adds a WHERE condition to filter out null prices
5. Prepares and executes the combined statement

## Solution

*Solution coming soon.*
