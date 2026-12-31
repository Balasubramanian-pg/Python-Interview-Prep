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
