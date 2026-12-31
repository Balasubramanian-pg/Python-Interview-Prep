---
Difficulty: Medium
Date: 2025-07-29
---

# 2020. Number of Accounts That Did Not Stream

## Problem Understanding

This problem asks us to find the number of accounts that:

1. Bought a subscription in 2021 (subscription started in 2021)
2. Did not have any stream session in 2021

Let's build the solution incrementally.

## Step 1: Identify accounts with subscriptions that started in 2021

```SQL
SELECT account_id
FROM Subscriptions
WHERE YEAR(start_date) = 2021
```

Explanation: This query identifies all accounts whose subscriptions started in 2021, which is the first condition we need to satisfy.

## Step 2: Identify accounts with streams in 2021

```SQL
SELECT DISTINCT account_id
FROM Streams
WHERE YEAR(stream_date) = 2021
```

Explanation: This query finds all accounts that had at least one stream session in 2021. We'll need to exclude these accounts from our final result.

## Step 3: Combine the conditions to find accounts that meet our criteria

```SQL
SELECT COUNT(*) AS accounts_count
FROM Subscriptions
WHERE YEAR(start_date) = 2021
  AND account_id NOT IN (
    SELECT account_id
    FROM Streams
    WHERE YEAR(stream_date) = 2021
  )
```

Explanation: This query counts the number of accounts that started a subscription in 2021 but did not have any stream sessions in 2021.

## Solution

*Solution coming soon.*
