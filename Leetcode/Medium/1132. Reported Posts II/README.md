---
Difficulty: Medium
Date: 2025-07-29
---

# 1132. Reported Posts II

## SQL Challenge: Calculating Average Daily Spam Removal Percentage

This problem requires us to calculate the average daily percentage of posts that were removed after being reported as spam. Let's break this down step by step to develop a comprehensive solution.

## Understanding the Problem

Before writing any SQL, I'll analyze what we need to calculate:

1. For each day, we need to find posts that were reported as spam
2. For those spam-reported posts, determine what percentage were eventually removed
3. Calculate the average of these daily percentages

The important points to note:

- We only care about posts reported as "spam" (not other reasons like "racism")
- A post counts as "removed" if it appears in the Removals table (regardless of removal date)
- We're calculating percentages per day, then averaging those percentages
- The final result should be rounded to 2 decimal places

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.
