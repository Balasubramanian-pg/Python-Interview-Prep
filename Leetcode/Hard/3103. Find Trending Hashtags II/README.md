---
Difficulty: Hard
Date: 2025-07-29
---

# 3103. Find Trending Hashtags II

Status: Not started
Difficulty: Hard
Category: Recrusive CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/find-trending-hashtags-ii
**Description**

Table: `Tweets`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- Step 1: Create a recursive CTE to extract hashtags from each tweet
WITH RECURSIVE extracted_hashtags AS (
    SELECT 
        tweet_id,
        SUBSTRING_INDEX(SUBSTRING_INDEX(tweet, ' ', numbers.n), ' ', -1) AS word,
        tweet
    FROM 
        Tweets
    CROSS JOIN (
        SELECT 1 AS n UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL
        SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL 
        SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL SELECT 10
    ) AS numbers
    WHERE 
        tweet_date BETWEEN '2024-02-01' AND '2024-02-29'
        AND numbers.n <= 1 + LENGTH(tweet) - LENGTH(REPLACE(tweet, ' ', ''))
),

-- Step 2: Filter only hashtags
hashtags AS (
    SELECT word AS hashtag
    FROM extracted_hashtags
    WHERE word LIKE '#%'
),

-- Step 3: Count occurrences of each hashtag
hashtag_counts AS (
    SELECT
        hashtag,
        COUNT(*) AS count
    FROM hashtags
    GROUP BY hashtag
)

-- Step 4: Get the top 3 trending hashtags
SELECT
    hashtag,
    count
FROM hashtag_counts
ORDER BY count DESC, hashtag DESC
LIMIT 3;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
