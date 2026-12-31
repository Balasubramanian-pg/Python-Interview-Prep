---
Difficulty: Hard
Date: 2025-07-29
---

# 1892. Page Recommendations II

## Problem Understanding

This problem asks us to recommend pages to users based on these criteria:

1. A page is recommended to a user if at least one of their friends likes it
2. A page should not be recommended if the user already likes it
3. We need to count how many friends of each user like each recommended page
4. Return all recommendations for all users

Let's break this down into steps:

## Step 1: Find all friendships (bidirectional)

```SQL
SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
UNION
SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
```

Explanation: In this table, friendship is bidirectional. For example, if (1,2) exists, it means user 1 and user 2 are friends. We need to represent this relationship in both directions, so we use UNION to create a comprehensive list of all friendships.

## Step 2: Find pages liked by friends

```SQL
WITH all_friendships AS (
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user_id,
    l.page_id
FROM all_friendships f
JOIN Likes l ON f.friend_id = l.user_id
```

Explanation: We join the friendships with the Likes table to find all pages that are liked by each user's friends.

## Step 3: Exclude pages already liked by the user

```SQL
WITH all_friendships AS (
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user_id,
    l.page_id
FROM all_friendships f
JOIN Likes l ON f.friend_id = l.user_id
LEFT JOIN Likes user_likes ON f.user_id = user_likes.user_id AND l.page_id = user_likes.page_id
WHERE user_likes.user_id IS NULL
```

Explanation: We add a LEFT JOIN to check if the user already likes the page. If user_likes.user_id IS NULL, it means the user doesn't like this page yet.

## Step 4: Count how many friends like each page

```SQL
WITH all_friendships AS (
    SELECT user1_id AS user_id, user2_id AS friend_id FROM Friendship
    UNION
    SELECT user2_id AS user_id, user1_id AS friend_id FROM Friendship
)
SELECT
    f.user_id,
    l.page_id,
    COUNT(DISTINCT f.friend_id) AS friends_likes
FROM all_friendships f
JOIN Likes l ON f.friend_id = l.user_id
LEFT JOIN Likes user_likes ON f.user_id = user_likes.user_id AND l.page_id = user_likes.page_id
WHERE user_likes.user_id IS NULL
GROUP BY f.user_id, l.page_id
```

Explanation: We use COUNT(DISTINCT f.friend_id) to count the number of distinct friends who like each page. We group by user_id and page_id to get the counts for each user-page combination.

## Solution

*Solution coming soon.*
