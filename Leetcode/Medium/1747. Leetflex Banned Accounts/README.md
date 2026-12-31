---
Difficulty: Medium
Date: 2025-07-29
---

# 1747. Leetflex Banned Accounts

## Problem Summary

We need to find accounts that should be banned because they were logged in from two different IP addresses at the same time. This means we need to identify accounts where login/logout periods from different IP addresses overlap.

Let's build the solution incrementally:

### Step 1: Self-join the LogInfo table to find overlapping login periods

```SQL
SELECT
    l1.account_id,
    l1.ip_address AS ip1,
    l2.ip_address AS ip2,
    l1.login AS login1,
    l1.logout AS logout1,
    l2.login AS login2,
    l2.logout AS logout2
FROM
    LogInfo l1
JOIN
    LogInfo l2 ON l1.account_id = l2.account_id
WHERE
    l1.ip_address != l2.ip_address;
```

Explanation: We start by joining the LogInfo table with itself to find records for the same account but with different IP addresses. This gives us pairs of login records with different IPs for each account.

### Step 2: Add condition to check for overlapping time periods

```SQL
SELECT
    l1.account_id,
    l1.ip_address AS ip1,
    l2.ip_address AS ip2,
    l1.login AS login1,
    l1.logout AS logout1,
    l2.login AS login2,
    l2.logout AS logout2
FROM
    LogInfo l1
JOIN
    LogInfo l2 ON l1.account_id = l2.account_id
WHERE
    l1.ip_address != l2.ip_address
    AND l1.login <= l2.logout
    AND l2.login <= l1.logout;
```

Explanation: Now we add a condition to check if the login periods overlap. Two time periods overlap if the start of one period is earlier than or equal to the end of the other period, AND vice versa. This logic detects any time overlap between the two login sessions.

### Step 3: Remove duplicate pairs and get distinct account IDs

```SQL
SELECT
    DISTINCT l1.account_id
FROM
    LogInfo l1
JOIN
    LogInfo l2 ON l1.account_id = l2.account_id
WHERE
    l1.ip_address != l2.ip_address
    AND l1.login <= l2.logout
    AND l2.login <= l1.logout
    AND l1.ip_address < l2.ip_address;  -- To avoid counting each pair twice
```

Explanation: We add `DISTINCT` to get each account only once. We also add a condition `l1.ip_address < l2.ip_address` to avoid counting each pair twice (since our self-join would otherwise include both (IP1, IP2) and (IP2, IP1) for the same account).

### Step 4: Simplify the solution by removing unnecessary columns

```SQL
SELECT
    DISTINCT account_id
FROM (
    SELECT
        l1.account_id
    FROM
        LogInfo l1
    JOIN
        LogInfo l2 ON l1.account_id = l2.account_id
    WHERE
        l1.ip_address != l2.ip_address
        AND l1.login <= l2.logout
        AND l2.login <= l1.logout
) AS banned_accounts;
```

Explanation: We further simplify our solution by keeping only the account_id column that we need in the final result.

## Solution

*Solution coming soon.*
