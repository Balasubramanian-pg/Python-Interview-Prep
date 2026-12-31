---
Difficulty: Hard
Date: 2025-07-29
---

# 1917. Leetcodify Friends Recommendations

## Problem Understanding

We need to recommend friends to users based on these criteria:

1. Users are not already friends
2. Users listened to the same 3 or more different songs on the same day

The recommendations are unidirectional, so if user X should be recommended to user Y, we need separate rows for both directions.

Let's break this down into steps:

## Step 1: Find pairs of users who listened to the same songs on the same day

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        day,
        song_id
    FROM Listens
    GROUP BY user_id, day, song_id
)
```

Explanation: First, I'm creating a CTE with distinct user-day-song combinations to eliminate potential duplicates in the input data.

## Step 2: Find pairs of users who listened to at least 3 same songs on the same day

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        day,
        song_id
    FROM Listens
    GROUP BY user_id, day, song_id
),
potential_recommendations AS (
    SELECT
        l1.user_id AS user_id,
        l2.user_id AS recommended_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id <> l2.user_id
    GROUP BY l1.user_id, l2.user_id, l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
```

Explanation: Now I join the user_listens table with itself to find pairs of different users who listened to the same songs on the same day. I group by the user pairs and day, then count distinct songs they have in common, filtering for 3 or more.

## Step 3: Exclude existing friendships

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        day,
        song_id
    FROM Listens
    GROUP BY user_id, day, song_id
),
friendship_both_ways AS (
    SELECT user1_id, user2_id FROM Friendship
    UNION
    SELECT user2_id, user1_id FROM Friendship
),
potential_recommendations AS (
    SELECT
        l1.user_id AS user_id,
        l2.user_id AS recommended_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id <> l2.user_id
    GROUP BY l1.user_id, l2.user_id, l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
SELECT
    pr.user_id,
    pr.recommended_id
FROM potential_recommendations pr
LEFT JOIN friendship_both_ways f ON
    pr.user_id = f.user1_id AND
    pr.recommended_id = f.user2_id
WHERE f.user1_id IS NULL
```

Explanation: I create a CTE to represent friendships in both directions, since the problem states that user1_id < user2_id in the Friendship table. Then I exclude pairs where a friendship already exists.

## Step 4: Remove duplicates in final result

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        day,
        song_id
    FROM Listens
    GROUP BY user_id, day, song_id
),
friendship_both_ways AS (
    SELECT user1_id, user2_id FROM Friendship
    UNION
    SELECT user2_id, user1_id FROM Friendship
),
potential_recommendations AS (
    SELECT
        l1.user_id AS user_id,
        l2.user_id AS recommended_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id <> l2.user_id
    GROUP BY l1.user_id, l2.user_id, l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
SELECT DISTINCT
    pr.user_id,
    pr.recommended_id
FROM potential_recommendations pr
LEFT JOIN friendship_both_ways f ON
    pr.user_id = f.user1_id AND
    pr.recommended_id = f.user2_id
WHERE f.user1_id IS NULL
```

Explanation: I add DISTINCT to the final SELECT to remove any potential duplicate recommendations for the same user pair.

## Solution

*Solution coming soon.*
