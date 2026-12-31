---
Difficulty: Medium
Date: 2025-07-29
---

# 1341. Movie Rating

## Problem

Return a single column `results` containing two values:
1. The **user name** who rated the greatest number of movies (tie-breaker: lexicographically smaller name).
2. The **movie title** with the highest average rating in **February 2020** (tie-breaker: lexicographically smaller title).

**Tables:**
- **`Movies`**: `movie_id` (`int`, PK), `title` (`varchar`)
- **`Users`**: `user_id` (`int`, PK), `name` (`varchar`)
- **`MovieRating`**: `movie_id` (`int`), `user_id` (`int`), `rating` (`int`), `created_at` (`date`)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
(
    -- Find user who rated the most movies (lex smallest name for ties)
    SELECT u.name AS results
    FROM Users u
    JOIN MovieRating mr ON u.user_id = mr.user_id
    GROUP BY u.user_id, u.name
    ORDER BY COUNT(*) DESC, u.name ASC
    LIMIT 1
)
UNION ALL
(
    -- Find movie with highest avg rating in Feb 2020 (lex smallest name for ties)
    SELECT m.title AS results
    FROM Movies m
    JOIN MovieRating mr ON m.movie_id = mr.movie_id
    WHERE mr.created_at BETWEEN '2020-02-01' AND '2020-02-29'
    GROUP BY m.movie_id, m.title
    ORDER BY AVG(mr.rating) DESC, m.title ASC
    LIMIT 1
);
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
