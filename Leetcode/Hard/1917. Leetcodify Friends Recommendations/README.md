---
Difficulty: Hard
Date: 2025-07-29
---

# 1917. Leetcodify Friends Recommendations

## Problem Understanding

We need to recommend friends to users based on these criteria:

1. Users are not already friends
2. Users listened to the same 3 or more different songs on the same day

The recommendations are unidirectional, so if user X should be recommended to user Y, we need separate rows for both directions.

Let's break this down into steps:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.
