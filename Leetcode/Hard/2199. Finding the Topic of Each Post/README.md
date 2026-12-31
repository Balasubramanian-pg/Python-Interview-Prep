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

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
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

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
