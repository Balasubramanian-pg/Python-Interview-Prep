---
Difficulty: Medium
Date: 2025-07-29
---

# 1158. Market Analysis I

## Problem: User Order Count in 2019

Write a solution to find, for each user, their `join_date` and the number of orders they made as a buyer in 2019.

Return the result table in any order.

**Tables:**

### 1. `Users` Table

This table contains information about users of an online shopping website.

| Column Name    | Type    | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `user_id`        | `int`     | Primary key, unique identifier for each user.                               |
| `join_date`      | `date`    | Date when the user joined the website.                                      |
| `favorite_brand` | `varchar` | User's favorite brand of items.                                            |

**Primary Key:** `user_id`

### 2. `Orders` Table

This table contains information about orders placed on the website.

| Column Name   | Type    | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `order_id`      | `int`     | Primary key, unique identifier for each order.                              |
| `order_date`    | `date`    | Date when the order was placed.                                             |
| `item_id`       | `int`     | Foreign key referencing `item_id` in the `Items` table.                    |
| `buyer_id`      | `int`     | Foreign key referencing `user_id` in the `Users` table, ID of the buyer.   |
| `seller_id`     | `int`     | Foreign key referencing `user_id` in the `Users` table, ID of the seller.  |

**Primary Key:** `order_id`
**Foreign Keys:** `item_id` references `Items.item_id`, `buyer_id` references `Users.user_id`, `seller_id` references `Users.user_id`

### 3. `Items` Table

This table contains information about items sold on the website.

| Column Name   | Type    | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `item_id`       | `int`     | Primary key, unique identifier for each item.                               |
| `item_brand`    | `varchar` | Brand of the item.                                                          |

**Primary Key:** `item_id`

**Constraints:**

*   For each user in the `Users` table, find their `join_date`.
*   Count the number of orders placed by each user as a buyer in the year 2019 from the `Orders` table.
*   Return a table with `buyer_id` (aliased as `buyer_id`), `join_date`, and `orders_in_2019` (the order count).
*   The result table can be in any order.

**Example Input:**

**`Users` Table:**

| user\_id | join\_date  | favorite\_brand |
| ----------- | ----------- | --------------- |
| 1         | 2018-01-01  | Lenovo        |
| 2         | 2018-02-09  | Samsung       |
| 3         | 2018-01-19  | LG            |
| 4         | 2018-05-21  | HP            |

**`Orders` Table:**

| order\_id | order\_date | item\_id | buyer\_id | seller\_id |
| ----------- | ----------- | ------- | --------- | --------- |
| 1         | 2019-08-01  | 4       | 1         | 2         |
| 2         | 2018-08-02  | 2       | 1         | 3         |
| 3         | 2019-08-03  | 3       | 2         | 3         |
| 4         | 2018-08-04  | 1       | 4         | 2         |
| 5         | 2018-08-04  | 1       | 3         | 4         |
| 6         | 2019-08-05  | 2       | 2         | 4         |

**`Items` Table:**

| item\_id | item\_brand |
| ----------- | ----------- |
| 1         | Samsung     |
| 2         | Lenovo      |
| 3         | LG          |
| 4         | HP          |

**Expected Output:**

| buyer\_id | join\_date  | orders\_in\_2019 |
| ----------- | ----------- | ---------------- |
| 1         | 2018-01-01  | 1                |
| 2         | 2018-02-09  | 2                |
| 3         | 2018-01-19  | 0                |
| 4         | 2018-05-21  | 0                |

**Explanation of Example Output:**

*   **User 1 (user\_id=1):** `join_date` is '2018-01-01'. In 2019, they placed 1 order (order\_id=1).
*   **User 2 (user\_id=2):** `join_date` is '2018-02-09'. In 2019, they placed 2 orders (order\_id=3 and order\_id=6).
*   **User 3 (user\_id=3):** `join_date` is '2018-01-19'. In 2019, they placed 0 orders.
*   **User 4 (user\_id=4):** `join_date` is '2018-05-21'. In 2019, they placed 0 orders.

The output table shows the `buyer_id`, `join_date`, and the count of orders placed in 2019 for each user.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT 
    u.user_id AS buyer_id,
    u.join_date,
    COUNT(CASE WHEN YEAR(o.order_date) = 2019 THEN 1 ELSE NULL END) AS orders_in_2019
FROM 
    Users u
LEFT JOIN 
    Orders o ON u.user_id = o.buyer_id AND YEAR(o.order_date) = 2019
GROUP BY 
    u.user_id, u.join_date
ORDER BY 
    u.user_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
