---
Difficulty: Medium
Date: 2025-07-29
---

# 1149. Article Views II

## Problem Analysis

From the Views table, we need to:

1. Group records by viewer_id and view_date
2. Count distinct articles viewed in each group
3. Filter for viewers who viewed more than one article
4. Return these viewer IDs in ascending order

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH ArticleCounts AS (
    SELECT
        viewer_id,
        view_date,
        COUNT(DISTINCT article_id) OVER(PARTITION BY viewer_id, view_date) AS article_count
    FROM Views
)

SELECT DISTINCT viewer_id AS id
FROM ArticleCounts
WHERE article_count > 1
ORDER BY viewer_id;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Confirm tie-breaker sort columns and directions match the specification.
