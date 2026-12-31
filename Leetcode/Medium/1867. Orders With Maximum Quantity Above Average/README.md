---
Difficulty: Medium
Date: 2025-07-29
---

# 1867. Orders With Maximum Quantity Above Average

## Problem Understanding

An "imbalanced order" is defined as one where the maximum quantity of any product in the order is strictly greater than the average quantity of every order (including itself). We need to:

1. Calculate the average quantity for each order
2. Find the maximum quantity for each order
3. Identify orders where the maximum quantity is greater than the average quantity of ALL orders

Let's break this down into steps:

## Step 1: Calculate the average quantity for each order

```SQL
SELECT
    order_id,
    SUM(quantity) / COUNT(*) AS avg_quantity
FROM OrdersDetails
GROUP BY order_id
```

Explanation: For each order, we sum up the quantities of all products and divide by the number of different products (COUNT(*)) to get the average quantity per order.

## Step 2: Calculate the maximum quantity for each order

```SQL
SELECT
    order_id,
    MAX(quantity) AS max_quantity
FROM OrdersDetails
GROUP BY order_id
```

Explanation: For each order, we find the maximum quantity of any single product in that order.

## Step 3: Combine the calculations

```SQL
SELECT
    order_id,
    SUM(quantity) / COUNT(*) AS avg_quantity,
    MAX(quantity) AS max_quantity
FROM OrdersDetails
GROUP BY order_id
```

Explanation: We combine the average and maximum calculations into a single query for efficiency.

## Step 4: Find the imbalanced orders

```SQL
WITH order_stats AS (
    SELECT
        order_id,
        SUM(quantity) / COUNT(*) AS avg_quantity,
        MAX(quantity) AS max_quantity
    FROM OrdersDetails
    GROUP BY order_id
)
SELECT o1.order_id
FROM order_stats o1
WHERE NOT EXISTS (
    SELECT 1
    FROM order_stats o2
    WHERE o1.max_quantity <= o2.avg_quantity
)
```

Explanation: We create a CTE (Common Table Expression) for our order statistics. Then we select orders (o1) where there does NOT exist any order (o2) whose average quantity is greater than or equal to o1's maximum quantity.

## Step 5: Simplify the solution using a cross join approach

```SQL
WITH order_stats AS (
    SELECT
        order_id,
        SUM(quantity) / COUNT(*) AS avg_quantity,
        MAX(quantity) AS max_quantity
    FROM OrdersDetails
    GROUP BY order_id
)
SELECT DISTINCT o1.order_id
FROM order_stats o1
JOIN order_stats o2
WHERE o1.max_quantity > ALL (
    SELECT avg_quantity
    FROM order_stats
)
```

Explanation: This alternative approach uses a subquery with the ALL operator to check if an order's maximum quantity is greater than ALL average quantities.

## Solution

*Solution coming soon.*
