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

### Reference SQL Solution

```sql
WITH Hashtags AS (
    SELECT
        -- Extract hashtag from tweet text
        SUBSTRING(tweet, LOCATE('#', tweet), LENGTH(tweet)) AS hashtag
    FROM Tweets
    WHERE tweet_date BETWEEN '2024-02-01' AND '2024-02-29'  -- Filter for February 2024
)

SELECT hashtag,COUNT(*) AS hashtag_count
FROM Hashtags
GROUP BY hashtag
ORDER BY hashtag_count DESC, hashtag
LIMIT 3;  -- Return only the top 3 hashtags
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
