---
Difficulty: Medium
Date: 2025-07-29
---

# 1949. Strong Friendship

## Problem Understanding

This problem asks us to find pairs of friends who have at least 3 common friends (a "strong friendship"). We need to:

1. Identify each friendship pair
2. Count how many common friends they have
3. Filter for pairs with at least 3 common friends

Let's build this solution incrementally.

## Step 1: Understand the friendship relationships

```SQL
SELECT * FROM Friendship
```

Explanation: First, let's understand our data. The Friendship table has pairs of user IDs where user1_id < user2_id. Each row represents a friendship between two users.

## Step 2: Find common friends for each pair

```SQL
SELECT f1.user1_id, f1.user2_id, f2.user2_id AS common_friend
FROM Friendship f1
JOIN Friendship f2 ON f1.user1_id = f2.user1_id AND f1.user2_id <> f2.user2_id
```

Explanation: This initial approach tries to find common friends by joining the table with itself. We're looking for cases where user1 from the first pair (f1) is friends with both user2 from f1 and another user from f2.

## Step 3: Rethinking our approach with a more comprehensive join

```SQL
SELECT a.user1_id, a.user2_id, c.user_id AS common_friend
FROM Friendship a
JOIN (
    -- Create a flattened view of all friendships
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
) b ON a.user1_id = b.user_id
JOIN (
    -- Create a flattened view of all friendships
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
) c ON a.user2_id = c.user_id AND b.friend_id = c.friend_id
```

Explanation: This approach wasn't quite right. The problem is more complex because we need to consider friendships in both directions. Let's rethink.

## Step 4: Correctly identifying common friends

```SQL
WITH FriendPairs AS (
    -- Create a normalized view where each friendship appears twice (in both directions)
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user1_id,
    f.user2_id,
    COUNT(*) AS common_friend
FROM
    Friendship f,
    FriendPairs fp1,
    FriendPairs fp2
WHERE
    f.user1_id = fp1.user_id AND
    f.user2_id = fp2.user_id AND
    fp1.friend_id = fp2.friend_id
GROUP BY
    f.user1_id, f.user2_id
HAVING
    COUNT(*) >= 3
```

Explanation: Here we first create a normalized view of friendships where each relationship appears in both directions. Then we join this with the original Friendship table to find pairs where both users are friends with the same third person (a common friend).

## Step 5: Final solution with optimized and clear logic

```SQL
WITH FriendPairs AS (
    -- Create a normalized view of friendships in both directions
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION ALL
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user1_id,
    f.user2_id,
    COUNT(*) AS common_friend
FROM
    Friendship f
JOIN FriendPairs fp1 ON f.user1_id = fp1.user_id
JOIN FriendPairs fp2 ON f.user2_id = fp2.user_id AND fp1.friend_id = fp2.friend_id
GROUP BY
    f.user1_id, f.user2_id
HAVING
    COUNT(*) >= 3
```

Explanation: This optimized solution uses explicit JOINs to find common friends between each friendship pair. We're joining the normalized friendship view twice - once for each user in the friendship - and matching when both users are friends with the same person.

## Solution

*Solution coming soon.*
