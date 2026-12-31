---
Difficulty: Hard
Date: 2025-07-29
---

# 1972. First and Last Call On the Same Day

## Problem Understanding

This problem asks us to:

1. Find users whose first and last calls on any day were with the same person
2. Count a user as being in a call regardless of whether they were the caller or recipient
3. Return the IDs of these users

Let's build this solution incrementally.

## Step 1: Normalize the calls data

```SQL
WITH NormalizedCalls AS (
    -- Convert the data to show each call from both perspectives
    SELECT caller_id AS user_id, recipient_id AS contact_id, call_time
    FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id AS contact_id, call_time
    FROM Calls
)
```

Explanation: First, we need to normalize the data so that each call appears twice - once from each participant's perspective. This way, we can easily track all calls for each user regardless of whether they were the caller or recipient.

## Step 2: Identify first and last calls for each user on each day

```SQL
WITH NormalizedCalls AS (
    SELECT caller_id AS user_id, recipient_id AS contact_id, call_time
    FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id AS contact_id, call_time
    FROM Calls
),
DailyCalls AS (
    SELECT
        user_id,
        DATE(call_time) AS call_date,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time) AS first_contact,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time DESC) AS last_contact
    FROM NormalizedCalls
)
```

Explanation: Using window functions, we identify the first and last contact for each user on each day. We partition by user_id and the date of the call, then order by call_time to get the first contact and by call_time DESC to get the last contact.

## Step 3: Filter for matching first and last contacts and get distinct users

```SQL
WITH NormalizedCalls AS (
    SELECT caller_id AS user_id, recipient_id AS contact_id, call_time
    FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id AS contact_id, call_time
    FROM Calls
),
DailyCalls AS (
    SELECT
        user_id,
        DATE(call_time) AS call_date,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time) AS first_contact,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time DESC) AS last_contact
    FROM NormalizedCalls
)
SELECT DISTINCT user_id
FROM DailyCalls
WHERE first_contact = last_contact
```

Explanation: Finally, we filter to include only rows where the first and last contact are the same person, then get the distinct user IDs.

## Step 4: Final optimized solution

```SQL
WITH NormalizedCalls AS (
    SELECT caller_id AS user_id, recipient_id AS contact_id, call_time
    FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id AS contact_id, call_time
    FROM Calls
),
DailyCalls AS (
    SELECT
        user_id,
        DATE(call_time) AS call_date,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time) AS first_contact,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time DESC) AS last_contact
    FROM NormalizedCalls
)
SELECT DISTINCT user_id
FROM DailyCalls
WHERE first_contact = last_contact
```

## Solution

*Solution coming soon.*
