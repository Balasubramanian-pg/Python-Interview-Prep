---
Difficulty: Easy
Date: 2025-07-29
---

# 1821. Find Customers With Positive Revenue this Year

## Problem Understanding

This problem asks us to find customer_ids who had positive revenue specifically in the year 2021. We need to:

1. Filter the data to only include records from 2021
2. Further filter to include only customers with positive revenue
3. Return just the customer_id column

Let's build this solution incrementally.

## Step 1: Select from the Customers table

```SQL
SELECT customer_id
FROM Customers
```

Explanation: We start with the basic structure of selecting the customer_id column from the Customers table.

## Step 2: Filter for records from the year 2021

```SQL
SELECT customer_id
FROM Customers
WHERE year = 2021
```

Explanation: We add a WHERE clause to filter only the records from the year 2021. This narrows down our dataset to just entries from that specific year.

## Step 3: Filter for positive revenue

```SQL
SELECT customer_id
FROM Customers
WHERE year = 2021 AND revenue > 0
```

Explanation: We add another condition to our WHERE clause using AND. This ensures we only get customers who had positive revenue (greater than 0) in 2021.

## Solution

*Solution coming soon.*
