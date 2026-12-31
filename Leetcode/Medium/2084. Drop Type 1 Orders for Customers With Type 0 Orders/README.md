---
Difficulty: Medium
Date: 2025-07-29
---

# 2084. Drop Type 1 Orders for Customers With Type 0 Orders

## Problem Understanding

In plain English, we need to:

1. Report all orders of type 0, regardless of customer
2. Report orders of type 1, but only if the customer has no orders of type 0
3. Essentially, for any customer who has at least one type 0 order, we ignore all their type 1 orders

Let's build the solution incrementally:

## Step 1: Identify customers who have type 0 orders

```SQL
SELECT DISTINCT customer_id
FROM Orders
WHERE order_type = 0;
```

Explanation: This query gives us a list of all the customers who have at least one order of type 0. These are the customers whose type 1 orders we will exclude.

## Step 2: Filter orders based on the criteria

```SQL
SELECT *
FROM Orders
WHERE order_type = 0
   OR (order_type = 1 AND customer_id NOT IN (
       SELECT customer_id
       FROM Orders
       WHERE order_type = 0
   ));
```

Explanation: This query returns two groups of orders:

- All orders of type 0 (first condition)
- Orders of type 1, but only for customers who don't appear in our subquery of customers with type 0 orders

## Step 3: Format the result to match the expected output

```SQL
SELECT order_id, customer_id, order_type
FROM Orders
WHERE order_type = 0
   OR (order_type = 1 AND customer_id NOT IN (
       SELECT customer_id
       FROM Orders
       WHERE order_type = 0
   ));
```

Explanation: We explicitly list the columns to return in our query, making sure they match the expected output format.

## Solution

*Solution coming soon.*
