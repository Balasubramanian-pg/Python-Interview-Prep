---
Difficulty: Medium
Date: 2025-07-29
---

# 2388. Change Null Values in a Table to the Previous Value

Status: Not started
Difficulty: Intermediate
Category: First_Value
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/change-null-values-in-a-table-to-the-previous-value
**Description**

Table: `CoffeeShop`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE FilledDrinks AS (
    -- Base case: first row (which is guaranteed to be non-NULL)
    SELECT
        id,
        drink,
        ROW_NUMBER() OVER (ORDER BY id) as row_num
    FROM CoffeeShop
    WHERE ROW_NUMBER() OVER (ORDER BY id) = 1

    UNION ALL

    -- Recursive case: rest of the rows
    SELECT
        c.id,
        COALESCE(c.drink, fd.drink) as drink,
        ROW_NUMBER() OVER (ORDER BY c.id) as row_num
    FROM CoffeeShop c
    JOIN FilledDrinks fd ON ROW_NUMBER() OVER (ORDER BY c.id) = fd.row_num + 1
)
SELECT
    id,
    drink
FROM FilledDrinks
ORDER BY id
```
