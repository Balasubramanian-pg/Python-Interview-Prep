---
Difficulty: Easy
Date: 2025-07-29
---

# 2230. The Users That Are Eligible for Discount

## Problem Understanding

This problem asks us to find users who are eligible for a discount based on these criteria:

1. They made a purchase within a specified date range (`startDate` to `endDate` inclusive)
2. The purchase amount is at least `minAmount`

We need to return the user IDs in ascending order.

## Step 1: Start with basic query structure

```SQL
SELECT user_id
FROM Purchases
```

Explanation: We begin with a simple query that selects user IDs from the Purchases table. This is our starting point.

## Step 2: Add the purchase amount filter

```SQL
SELECT user_id
FROM Purchases
WHERE amount >= 1000
```

Explanation: We add a filter to only include purchases with an amount of at least `minAmount` (1000 in the example).

## Step 3: Add the date range filter

```SQL
SELECT user_id
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp <= '2022-03-20 23:59:59'
```

Explanation: We add a date range filter. We need to include the entire `startDate` and `endDate`.

## Step 4: Adjust the end date based on problem description

```SQL
SELECT user_id
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp < '2022-03-21 00:00:00'
```

Explanation: The problem states that `endDate` should be considered as the start of the day. To include the entire day of `endDate`, we need to use the start of the next day as the upper bound (exclusive).

## Step 5: Select distinct users and add ordering

```SQL
SELECT DISTINCT user_id
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp < '2022-03-21 00:00:00'
ORDER BY user_id
```

Explanation: We use DISTINCT to ensure each eligible user appears only once in the result, and we add ORDER BY to sort the results by user_id as required.

## Solution

*Solution coming soon.*
