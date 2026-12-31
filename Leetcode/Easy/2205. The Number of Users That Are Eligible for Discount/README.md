---
Difficulty: Easy
Date: 2025-07-29
---

# 2205. The Number of Users That Are Eligible for Discount

## Problem Understanding

This problem asks us to count users who are eligible for a discount based on these criteria:

1. They made a purchase within a specified date range (`startDate` to `endDate` inclusive)
2. The purchase amount is at least `minAmount`

We need to count distinct users who meet both conditions.

## Step 1: Start with basic query structure

```SQL
SELECT COUNT(*) AS user_cnt
FROM Purchases
```

Explanation: We begin with a simple query that counts records from the Purchases table. This is our starting point.

## Step 2: Add the purchase amount filter

```SQL
SELECT COUNT(*) AS user_cnt
FROM Purchases
WHERE amount >= 1000
```

Explanation: We add a filter to only include purchases with an amount of at least `minAmount` (1000 in the example).

## Step 3: Add the date range filter

```SQL
SELECT COUNT(*) AS user_cnt
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp <= '2022-03-20 23:59:59'
```

Explanation: We now add a date range filter. Note that we need to be inclusive of the entire `endDate`, so we set the time to the end of the day.

## Step 4: Wait - the problem says endDate should be the start of the day

```SQL
SELECT COUNT(*) AS user_cnt
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp < '2022-03-21 00:00:00'
```

Explanation: After re-reading the problem, both dates should be considered as the start of the day. So the end date should be interpreted as "before the start of the next day" to include the entire day.

## Step 5: Count distinct users, not purchases

```SQL
SELECT COUNT(DISTINCT user_id) AS user_cnt
FROM Purchases
WHERE amount >= 1000
AND time_stamp >= '2022-03-08 00:00:00'
AND time_stamp < '2022-03-21 00:00:00'
```

Explanation: We use COUNT(DISTINCT user_id) to count unique users rather than purchases, since a user might have multiple qualifying purchases.

## Step 6: Make the query parameters flexible

```SQL
SELECT COUNT(DISTINCT user_id) AS user_cnt
FROM Purchases
WHERE amount >= minAmount
AND time_stamp >= startDate
AND time_stamp < DATE_ADD(endDate, INTERVAL 1 DAY)
```

Explanation: For flexibility, we'd use parameters instead of hard-coded values. Since the problem says endDate refers to the start of the day, we need to add 1 day to include the entire last day.

## Solution

*Solution coming soon.*
