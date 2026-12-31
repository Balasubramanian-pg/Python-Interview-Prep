---
Difficulty: Medium
Date: 2025-07-29
---

# 3087. Find Trending Hashtags

## Problem

Find the **top 3 trending hashtags** posted in **February 2024**. Each tweet contains at most one hashtag.

**Table:**
- **`Tweets`**: `user_id` (`int`), `tweet_id` (`int`, PK), `tweet` (`varchar`), `tweet_date` (`date`)

**Output:**
Return `hashtag` and `hashtag_count`, ordered by `hashtag_count DESC`, `hashtag DESC`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
