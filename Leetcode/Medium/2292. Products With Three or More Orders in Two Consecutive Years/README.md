---
Difficulty: Medium
Date: 2025-07-29
---

# 2292. Products With Three or More Orders in Two Consecutive Years

## Problem Understanding

This problem asks us to find products that were ordered at least 3 times in each of two consecutive years. We need to:

1. Count how many times each product was ordered in each year
2. Find products that have at least 3 orders in a year
3. Check if any product has at least 3 orders in two consecutive years

## Step 1: Count orders by product and year

```SQL
SELECT product_id, YEAR(purchase_date) AS year, COUNT(*) AS order_count
FROM Orders
GROUP BY product_id, YEAR(purchase_date)
```

Explanation: We start by counting how many times each product was ordered in each year. We extract the year from purchase_date and group by both product_id and year.

## Step 2: Filter for products with at least 3 orders in a year

```SQL
SELECT product_id, YEAR(purchase_date) AS year
FROM Orders
GROUP BY product_id, YEAR(purchase_date)
HAVING COUNT(*) >= 3
```

Explanation: We modify our query to include only products that were ordered at least 3 times in a given year.

## Step 3: Find consecutive years with at least 3 orders

```SQL
SELECT a.product_id
FROM (
    SELECT product_id, YEAR(purchase_date) AS year
    FROM Orders
    GROUP BY product_id, YEAR(purchase_date)
    HAVING COUNT(*) >= 3
) a
JOIN (
    SELECT product_id, YEAR(purchase_date) AS year
    FROM Orders
    GROUP BY product_id, YEAR(purchase_date)
    HAVING COUNT(*) >= 3
) b ON a.product_id = b.product_id AND a.year = b.year - 1
```

Explanation: We use a self-join to find products that appear in the filtered results for two consecutive years. We join on product_id and where one year is one less than the other.

## Step 4: Return distinct product IDs

```SQL
SELECT DISTINCT a.product_id
FROM (
    SELECT product_id, YEAR(purchase_date) AS year
    FROM Orders
    GROUP BY product_id, YEAR(purchase_date)
    HAVING COUNT(*) >= 3
) a
JOIN (
    SELECT product_id, YEAR(purchase_date) AS year
    FROM Orders
    GROUP BY product_id, YEAR(purchase_date)
    HAVING COUNT(*) >= 3
) b ON a.product_id = b.product_id AND a.year = b.year - 1
```

Explanation: We add DISTINCT to ensure each product is listed only once in our final result, even if it was ordered 3+ times in more than two consecutive years.

## Solution

*Solution coming soon.*
