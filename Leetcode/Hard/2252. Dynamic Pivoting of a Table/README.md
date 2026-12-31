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

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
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

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
