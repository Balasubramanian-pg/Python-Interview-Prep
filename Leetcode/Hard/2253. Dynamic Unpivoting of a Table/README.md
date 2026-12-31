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

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets.

### Reference SQL Solution

```sql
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

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
