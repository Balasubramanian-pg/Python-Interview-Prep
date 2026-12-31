---
Difficulty: Medium
Date: 2025-07-29
---

# 2228. Users With Two Purchases Within Seven Days

## Problem Understanding

This problem asks us to find users who have made any two purchases that are at most 7 days apart. This means we need to:

1. Find all pairs of purchases for each user
2. Calculate the date difference between each pair
3. Select users who have at least one pair with a date difference ≤ 7 days
4. Order the results by user_id

## Step 1: Start with basic query structure

```SQL
SELECT DISTINCT user_id
FROM Purchases
```

Explanation: We begin with a simple query that selects distinct user IDs from the Purchases table. This is our starting point.

## Step 2: Self-join to compare purchases

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
```

Explanation: We perform a self-join on the Purchases table to compare each purchase with other purchases by the same user. This creates pairs of purchases for each user.

## Step 3: Add condition to avoid comparing a purchase with itself

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id <> p2.purchase_id
```

Explanation: We add a condition to ensure we don't compare a purchase with itself by checking that the purchase IDs are different.

## Step 4: Calculate date difference and filter

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id <> p2.purchase_id
WHERE DATEDIFF(p1.purchase_date, p2.purchase_date) BETWEEN 0 AND 7
```

Explanation: We use the DATEDIFF function to calculate the number of days between two purchase dates. We filter for pairs where the difference is between 0 and 7 days.

## Step 5: Wait - we need to consider the absolute difference

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id <> p2.purchase_id
WHERE ABS(DATEDIFF(p1.purchase_date, p2.purchase_date)) BETWEEN 0 AND 7
```

Explanation: Since we don't know which purchase came first, we use the absolute value of the date difference to ensure we catch all pairs that are at most 7 days apart.

## Step 6: Avoid duplicate pairs (p1,p2) and (p2,p1)

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id < p2.purchase_id
WHERE ABS(DATEDIFF(p1.purchase_date, p2.purchase_date)) BETWEEN 0 AND 7
```

Explanation: To avoid counting the same pair of purchases twice, we use `p1.purchase_id < p2.purchase_id` instead of `p1.purchase_id <> p2.purchase_id`. This ensures each pair is considered only once.

## Step 7: Add the ORDER BY clause

```SQL
SELECT DISTINCT p1.user_id
FROM Purchases p1
JOIN Purchases p2
ON p1.user_id = p2.user_id
AND p1.purchase_id < p2.purchase_id
WHERE ABS(DATEDIFF(p1.purchase_date, p2.purchase_date)) BETWEEN 0 AND 7
ORDER BY p1.user_id
```

Explanation: We add the ORDER BY clause to sort the results by user_id as required.

## Solution

*Solution coming soon.*
