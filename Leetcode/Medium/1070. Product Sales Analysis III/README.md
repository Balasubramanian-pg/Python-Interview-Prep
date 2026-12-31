---
Difficulty: Medium
Date: 2025-07-29
---

# 1070. Product Sales Analysis III

## Problem: First Year of Sales for Each Product

Write a solution to select the `product_id`, `year` (as `first_year`), `quantity`, and `price` for the very first year each product was sold.

Return the resulting table in any order.

**Tables:**

### 1. `Sales` Table

This table contains sales information for products across different years.

| Column Name | Type  | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `sale_id`     | `int`   | Primary key (part 1), unique identifier for each sale.                      |
| `product_id`  | `int`   | Foreign key, identifier of the product sold, references `Product.product_id`. |
| `year`        | `int`   | Primary key (part 2), year of the sale.                                    |
| `quantity`    | `int`   | Quantity of the product sold in the sale.                                   |
| `price`       | `int`   | Price per unit of the product in the sale.                                  |

**Primary Key:** (`sale_id`, `year`)
**Foreign Key:** `product_id` references `Product.product_id`

### 2. `Product` Table

This table contains information about products.

| Column Name  | Type    | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `product_id`   | `int`     | Primary key, unique identifier for each product.                            |
| `product_name` | `varchar` | Name of the product.                                                        |

**Primary Key:** `product_id`

**Constraints:**

*   For each `product_id`, find the minimum `year` in the `Sales` table where that product was sold.
*   Retrieve the `product_id`, the minimum `year` (as `first_year`), and the corresponding `quantity` and `price` from the `Sales` table for that first year.
*   Return the result table in any order.

**Example Input:**

**`Sales` Table:**

| sale\_id | product\_id | year | quantity | price |
| ------- | ----------- | ---- | -------- | ----- |
| 1     | 100         | 2008 | 10       | 5000  |
| 2     | 100         | 2009 | 12       | 5000  |
| 7     | 200         | 2011 | 15       | 9000  |

**`Product` Table:**

| product\_id | product\_name |
| ----------- | ------------- |
| 100       | Nokia         |
| 200       | Apple         |
| 300       | Samsung       |

**Expected Output:**

| product\_id | first\_year | quantity | price |
| ----------- | ----------- | -------- | ----- |
| 100       | 2008        | 10       | 5000  |
| 200       | 2011        | 15       | 9000  |

**Explanation of Example Output:**

*   **product\_id = 100 (Nokia):** Sold in years 2008 and 2009. The first year of sale is 2008. The record for the first year is (product\_id=100, year=2008, quantity=10, price=5000).
*   **product\_id = 200 (Apple):** Sold in year 2011. The first year of sale is 2011. The record for the first year is (product\_id=200, year=2011, quantity=15, price=9000).
*   **product\_id = 300 (Samsung):** Not sold in the `Sales` table.  Therefore, no output for this product.

The output table contains the `product_id`, the `first_year` of sale, and the `quantity` and `price` from the `Sales` record corresponding to the first year of sale for each product.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH FirstYearSales AS (
    SELECT 
        product_id,
        MIN(year) AS first_year
    FROM 
        Sales
    GROUP BY 
        product_id
)

SELECT 
    s.product_id,
    f.first_year,
    s.quantity,
    s.price
FROM 
    Sales s
JOIN 
    FirstYearSales f ON s.product_id = f.product_id AND s.year = f.first_year;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
