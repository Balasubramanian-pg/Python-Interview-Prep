---
Difficulty: Hard
Date: 2025-07-29
---

# 2199. Finding the Topic of Each Post

## Problem Understanding

This problem asks us to find topics of posts based on keywords that appear in the post content. We have two tables:

1. `Keywords` table with topic IDs and words related to those topics
2. `Posts` table with post IDs and content

We need to check if any keywords from the `Keywords` table appear in the content of the `Posts` table. The case doesn't matter (case insensitive). Then we need to return each post with its topics:

- If no keywords match, return "Ambiguous!"
- If keywords match, return a comma-separated list of distinct topic IDs in ascending order

Let's build the solution incrementally.

## Step 1: Start with basic query structure

```SQL
SELECT post_id
FROM Posts
```

Explanation: We begin with a simple query that selects the post IDs from the Posts table. This is our starting point.

## Step 2: Join the Keywords table

```SQL
SELECT Posts.post_id, Keywords.topic_id
FROM Posts
LEFT JOIN Keywords ON LOWER(Posts.content) LIKE CONCAT('% ', LOWER(Keywords.word), ' %')
```

Explanation: We need to join the Posts table with the Keywords table to find matches between post content and keywords. The LEFT JOIN ensures we keep all posts, even those without matching keywords. We use LOWER() to make the comparison case-insensitive and CONCAT with spaces to ensure we're matching whole words.

## Step 3: Fix the word matching to handle edge cases

```SQL
SELECT Posts.post_id, Keywords.topic_id
FROM Posts
LEFT JOIN Keywords ON
    LOWER(CONCAT(' ', Posts.content, ' ')) LIKE CONCAT('% ', LOWER(Keywords.word), ' %')
```

Explanation: Our previous approach might miss words at the beginning or end of the content. By adding spaces before and after the content, we ensure that all occurrences are caught correctly.

## Step 4: Group the results by post_id

```SQL
SELECT
    Posts.post_id,
    GROUP_CONCAT(DISTINCT Keywords.topic_id ORDER BY Keywords.topic_id) AS topic
FROM Posts
LEFT JOIN Keywords ON
    LOWER(CONCAT(' ', Posts.content, ' ')) LIKE CONCAT('% ', LOWER(Keywords.word), ' %')
GROUP BY Posts.post_id
```

Explanation: We use GROUP_CONCAT to combine all matching topic IDs for each post. The DISTINCT keyword ensures we don't have duplicate topic IDs, and ORDER BY sorts them in ascending order.

## Step 5: Handle the "Ambiguous!" case

```SQL
SELECT
    Posts.post_id,
    CASE
        WHEN GROUP_CONCAT(DISTINCT Keywords.topic_id ORDER BY Keywords.topic_id) IS NULL THEN 'Ambiguous!'
        ELSE GROUP_CONCAT(DISTINCT Keywords.topic_id ORDER BY Keywords.topic_id)
    END AS topic
FROM Posts
LEFT JOIN Keywords ON
    LOWER(CONCAT(' ', Posts.content, ' ')) LIKE CONCAT('% ', LOWER(Keywords.word), ' %')
GROUP BY Posts.post_id
```

Explanation: We use a CASE statement to check if there are any matching topics. If there are none (NULL result from GROUP_CONCAT), we return "Ambiguous!".

## Step 6: The LIKE operator with % might be too generous. Let's ensure exact word matching

```SQL
SELECT
    p.post_id,
    IFNULL(GROUP_CONCAT(DISTINCT k.topic_id ORDER BY k.topic_id), 'Ambiguous!') AS topic
FROM Posts p
LEFT JOIN Keywords k ON
    INSTR(CONCAT(' ', LOWER(p.content), ' '), CONCAT(' ', LOWER(k.word), ' ')) > 0
GROUP BY p.post_id
```

Explanation: The LIKE operator with % might match partial words. Instead, we use INSTR to find exact word matches by adding spaces around both the content and the keyword. IFNULL is a more concise way to handle the "Ambiguous!" case.

## Solution

*Solution coming soon.*
