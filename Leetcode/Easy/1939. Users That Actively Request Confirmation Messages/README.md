---
Difficulty: Easy
Date: 2025-07-29
---

# 1939. Users That Actively Request Confirmation Messages

## Problem Understanding

This problem asks us to find users who requested confirmation messages twice within a 24-hour window. We need to:

1. Look at the Confirmations table
2. Find pairs of records for the same user
3. Check if these pairs are within 24 hours of each other
4. Return the user_ids that meet this condition

Let's build this solution incrementally.

## Step 1: Basic structure with self-join

```SQL
SELECT DISTINCT c1.user_id
FROM Confirmations c1
JOIN Confirmations c2 ON c1.user_id = c2.user_id
```

Explanation: We start by joining the Confirmations table with itself to create pairs of confirmation records for the same user. We use two aliases (c1 and c2) to represent the first and second confirmation requests.

## Step 2: Add condition to ensure different confirmation requests

```SQL
SELECT DISTINCT c1.user_id
FROM Confirmations c1
JOIN Confirmations c2 ON c1.user_id = c2.user_id
WHERE c1.time_stamp < c2.time_stamp
```

Explanation: We add a condition to ensure we're comparing different confirmation requests by requiring that c1's timestamp comes before c2's timestamp. This prevents comparing a record with itself.

## Step 3: Add the 24-hour window condition

```SQL
SELECT DISTINCT c1.user_id
FROM Confirmations c1
JOIN Confirmations c2 ON c1.user_id = c2.user_id
WHERE c1.time_stamp < c2.time_stamp
  AND c2.time_stamp <= DATE_ADD(c1.time_stamp, INTERVAL 24 HOUR)
```

Explanation: Now we add the crucial 24-hour window condition. The second timestamp (c2) must be less than or equal to 24 hours after the first timestamp (c1). This captures all pairs within a 24-hour window.

## Step 4: Final solution with simplified time difference check

```SQL
SELECT DISTINCT c1.user_id
FROM Confirmations c1
JOIN Confirmations c2 ON c1.user_id = c2.user_id
WHERE c1.time_stamp < c2.time_stamp
  AND TIMESTAMPDIFF(SECOND, c1.time_stamp, c2.time_stamp) <= 24*60*60
```

Explanation: This is an alternative approach that uses TIMESTAMPDIFF to calculate the difference in seconds between the two timestamps, ensuring it's less than or equal to 86,400 seconds (24 hours).

## Solution

*Solution coming soon.*
