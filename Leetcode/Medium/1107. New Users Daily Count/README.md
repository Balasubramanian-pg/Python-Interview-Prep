---
Difficulty: Medium
Date: 2025-07-29
---

# 1107. New Users Daily Count

## Problem Analysis

We need to:

1. Find users' first login dates
2. Count users who first logged in on each date
3. Only include dates within 90 days from 2019-06-30
4. Return login_date and user_count

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation.
