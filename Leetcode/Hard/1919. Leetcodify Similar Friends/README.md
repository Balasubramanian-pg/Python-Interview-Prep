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

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates.
