---
Difficulty: Medium
Date: 2025-07-29
---

# 1951. All the Pairs With the Maximum Number of Common Followers

## Problem Understanding

This problem asks us to:

1. Find all pairs of users and count their common followers
2. Identify the maximum count of common followers
3. Return all pairs that have this maximum count
4. Ensure user1_id < user2_id in our output

Let's build this solution incrementally.

## Step 1: Set up a way to find common followers

```SQL
SELECT r1.user_id AS user1_id, r2.user_id AS user2_id, r1.follower_id AS common_follower
FROM Relations r1
JOIN Relations r2 ON r1.follower_id = r2.follower_id AND r1.user_id < r2.user_id
```

Explanation: We join the Relations table with itself to find pairs of users who share the same follower. The condition r1.user_id < r2.user_id ensures we only get each pair once (with the smaller ID first).

## Step 2: Count common followers for each pair

```SQL
SELECT r1.user_id AS user1_id, r2.user_id AS user2_id, COUNT(*) AS common_followers
FROM Relations r1
JOIN Relations r2 ON r1.follower_id = r2.follower_id AND r1.user_id < r2.user_id
GROUP BY r1.user_id, r2.user_id
```

Explanation: Now we group the results by user pairs and count how many common followers each pair has. This gives us a count of common followers for each unique user pair.

## Step 3: Find pairs with the maximum count

```SQL
WITH CommonFollowers AS (
    SELECT r1.user_id AS user1_id, r2.user_id AS user2_id, COUNT(*) AS cnt
    FROM Relations r1
    JOIN Relations r2 ON r1.follower_id = r2.follower_id AND r1.user_id < r2.user_id
    GROUP BY r1.user_id, r2.user_id
)
SELECT user1_id, user2_id
FROM CommonFollowers
WHERE cnt = (SELECT MAX(cnt) FROM CommonFollowers)
```

Explanation: We create a Common Table Expression (CTE) to store the count of common followers for each pair, then filter for only those pairs that have the maximum count.

## Solution

*Solution coming soon.*
