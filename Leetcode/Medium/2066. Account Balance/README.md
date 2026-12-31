---
Difficulty: Medium
Date: 2025-07-29
---

# 2066. Account Balance

## Problem Understanding

In plain English, we need to:

1. Calculate the running balance for each account after each transaction
2. For deposits, we add to the balance
3. For withdrawals, we subtract from the balance
4. Return results sorted by account_id and then by day
5. The starting balance is 0 for all accounts

Let's build the solution incrementally:

## Step 1: Start with the basic structure and identify what we need

```SQL
SELECT
    account_id,
    day
FROM Transactions
ORDER BY account_id, day;
```

Explanation: We begin with selecting the account_id and day columns from the Transactions table, which will be part of our final output. We're also sorting as required in the problem - first by account_id and then by day.

## Step 2: Calculate the impact of each transaction on the balance

```SQL
SELECT
    account_id,
    day,
    CASE
        WHEN type = 'Deposit' THEN amount
        WHEN type = 'Withdraw' THEN -amount
    END AS transaction_impact
FROM Transactions
ORDER BY account_id, day;
```

Explanation: We need to convert the transaction type to a numeric impact on the balance. Deposits add to the balance (positive), and withdrawals reduce the balance (negative). The CASE statement helps us make this conversion.

## Step 3: Calculate the running balance using a window function

```SQL
SELECT
    account_id,
    day,
    SUM(CASE
        WHEN type = 'Deposit' THEN amount
        WHEN type = 'Withdraw' THEN -amount
    END) OVER (
        PARTITION BY account_id
        ORDER BY day
    ) AS balance
FROM Transactions
ORDER BY account_id, day;
```

Explanation: Now we use the SUM window function with OVER clause to create a running total. The PARTITION BY account_id means we calculate the running total separately for each account. The ORDER BY day means we accumulate the sum chronologically. This gives us the balance after each transaction.

## Solution

*Solution coming soon.*
