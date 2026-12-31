---
Difficulty: Medium
Date: 2025-07-29
---

# 1831. Maximum Transaction Each Day

## Problem Understanding

The problem asks us to find transaction IDs that have the maximum amount for each day. If multiple transactions share the maximum amount on the same day, we should include all of them. The result should be ordered by transaction_id in ascending order.

Let's break this down into steps:

## Step 1: Understand the basic table structure

```SQL
SELECT *
FROM Transactions
```

Explanation: First, I'm just looking at the table structure. We have transaction_id, day, and amount columns. We need to find the maximum amount for each day.

## Step 2: Group transactions by day

```SQL
SELECT DATE(day) AS transaction_date, MAX(amount) AS max_amount
FROM Transactions
GROUP BY DATE(day)
```

Explanation: We need to extract just the date part from the datetime column, then find the maximum amount for each date. We use DATE() function to extract only the date part from the datetime value, ignoring the time component.

## Step 3: Use a subquery to match transactions with the maximum amount

```SQL
SELECT transaction_id
FROM Transactions t
WHERE (DATE(t.day), t.amount) IN (
    SELECT DATE(day) AS transaction_date, MAX(amount) AS max_amount
    FROM Transactions
    GROUP BY DATE(day)
)
ORDER BY transaction_id
```

Explanation: We're creating a subquery that produces pairs of (date, max_amount). Then in the outer query, we select transaction_ids where the (date, amount) pair matches one from our subquery. This finds transactions that have the maximum amount for their day.

## Step 4: Refine the solution using JOIN

```SQL
SELECT t.transaction_id
FROM Transactions t
JOIN (
    SELECT DATE(day) AS transaction_date, MAX(amount) AS max_amount
    FROM Transactions
    GROUP BY DATE(day)
) max_by_day
ON DATE(t.day) = max_by_day.transaction_date AND t.amount = max_by_day.max_amount
ORDER BY t.transaction_id
```

Explanation: Another approach is to use a JOIN instead of WHERE IN. We join the Transactions table with our subquery on matching both the date and having the maximum amount for that date.

## Step 5: Solution using window functions (for the follow-up question)

```SQL
SELECT transaction_id
FROM (
    SELECT
        transaction_id,
        RANK() OVER (PARTITION BY DATE(day) ORDER BY amount DESC) AS rnk
    FROM Transactions
) ranked
WHERE rnk = 1
ORDER BY transaction_id
```

Explanation: This approach uses a window function (RANK) to assign a rank to each transaction based on its amount within each day group. Transactions with the highest amount on their day will have rank = 1. We then filter to keep only those transactions.

## Solution

*Solution coming soon.*
