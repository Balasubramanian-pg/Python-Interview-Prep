---
Difficulty: Medium
Date: 2025-07-29
---

# 2051. The Category of Each Member in the Store

## Problem Understanding

This problem asks us to categorize store members based on their conversion rate:

1. Diamond: conversion rate ≥ 80
2. Gold: 50 ≤ conversion rate < 80
3. Silver: conversion rate < 50
4. Bronze: never visited the store

The conversion rate is calculated as: (100 × total purchases) / total visits.

Let's build the solution incrementally.

## Step 1: Count visits and purchases for each member

```SQL
WITH MemberStats AS (
    SELECT
        m.member_id,
        m.name,
        COUNT(v.visit_id) AS total_visits,
        COUNT(p.visit_id) AS total_purchases
    FROM Members m
    LEFT JOIN Visits v ON m.member_id = v.member_id
    LEFT JOIN Purchases p ON v.visit_id = p.visit_id
    GROUP BY m.member_id, m.name
)
```

Explanation: This Common Table Expression (CTE) calculates the total visits and purchases for each member by joining the Members, Visits, and Purchases tables.

## Step 2: Calculate conversion rate and determine category

```SQL
WITH MemberStats AS (
    SELECT
        m.member_id,
        m.name,
        COUNT(v.visit_id) AS total_visits,
        COUNT(p.visit_id) AS total_purchases
    FROM Members m
    LEFT JOIN Visits v ON m.member_id = v.member_id
    LEFT JOIN Purchases p ON v.visit_id = p.visit_id
    GROUP BY m.member_id, m.name
)
SELECT
    member_id,
    name,
    CASE
        WHEN total_visits = 0 THEN 'Bronze'
        WHEN (100.0 * total_purchases / total_visits) >= 80 THEN 'Diamond'
        WHEN (100.0 * total_purchases / total_visits) >= 50 THEN 'Gold'
        ELSE 'Silver'
    END AS category
FROM MemberStats
```

Explanation: Using the data from our CTE, we calculate the conversion rate for each member and assign the appropriate category based on the given criteria.

## Step 3: Handle edge cases and ensure correct calculation

The above solution has one potential issue - division by zero for members who never visited. Let's ensure our solution handles this correctly:

```SQL
WITH MemberStats AS (
    SELECT
        m.member_id,
        m.name,
        COUNT(v.visit_id) AS total_visits,
        COUNT(p.visit_id) AS total_purchases
    FROM Members m
    LEFT JOIN Visits v ON m.member_id = v.member_id
    LEFT JOIN Purchases p ON v.visit_id = p.visit_id
    GROUP BY m.member_id, m.name
)
SELECT
    member_id,
    name,
    CASE
        WHEN total_visits = 0 THEN 'Bronze'
        WHEN (100.0 * total_purchases / total_visits) >= 80 THEN 'Diamond'
        WHEN (100.0 * total_purchases / total_visits) >= 50 THEN 'Gold'
        ELSE 'Silver'
    END AS category
FROM MemberStats
```

Actually, this solution already handles the edge case correctly. For members who never visited (total_visits = 0), the 'Bronze' category is assigned before attempting to calculate the conversion rate, avoiding division by zero.

## Solution

*Solution coming soon.*
