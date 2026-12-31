---
Difficulty: Hard
Date: 2025-07-29
---

# 1919. Leetcodify Similar Friends

## Problem Understanding

This problem asks us to find "similar friends" based on these criteria:

1. The users must be friends (already connected in the Friendship table)
2. They must have listened to 3 or more of the same songs on the same day
3. The output should maintain the ordering where user1_id < user2_id

Let's break this down into steps:

## Step 1: Find distinct user-song-day combinations

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        song_id,
        day
    FROM Listens
    GROUP BY user_id, song_id, day
)
```

Explanation: First, we create a CTE to get distinct combinations of user_id, song_id, and day to handle potential duplicates in the input data.

## Step 2: Find pairs of users who listened to the same songs on the same day

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        song_id,
        day
    FROM Listens
    GROUP BY user_id, song_id, day
),
common_listens AS (
    SELECT
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END AS user1_id,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END AS user2_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id < l2.user_id
    GROUP BY
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END,
        l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
```

Explanation: We join the user_listens table with itself to find pairs of users who listened to the same songs on the same day. We use CASE statements to ensure user1_id < user2_id as specified in the problem. We group by the user pair and day, then count distinct songs they have in common, filtering for 3 or more.

## Step 3: Join with Friendship table to only include friends

```SQL
WITH user_listens AS (
    SELECT
        user_id,
        song_id,
        day
    FROM Listens
    GROUP BY user_id, song_id, day
),
common_listens AS (
    SELECT
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END AS user1_id,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END AS user2_id,
        l1.day,
        COUNT(DISTINCT l1.song_id) AS common_songs
    FROM user_listens l1
    JOIN user_listens l2 ON
        l1.day = l2.day AND
        l1.song_id = l2.song_id AND
        l1.user_id < l2.user_id
    GROUP BY
        CASE WHEN l1.user_id < l2.user_id THEN l1.user_id ELSE l2.user_id END,
        CASE WHEN l1.user_id < l2.user_id THEN l2.user_id ELSE l1.user_id END,
        l1.day
    HAVING COUNT(DISTINCT l1.song_id) >= 3
)
SELECT DISTINCT
    cl.user1_id,
    cl.user2_id
FROM common_listens cl
JOIN Friendship f ON
    cl.user1_id = f.user1_id AND
    cl.user2_id = f.user2_id
```

Explanation: We join the common_listens CTE with the Friendship table to ensure we only include pairs where the users are already friends. The DISTINCT keyword ensures we don't have duplicate pairs in the final result.

## Solution

*Solution coming soon.*
