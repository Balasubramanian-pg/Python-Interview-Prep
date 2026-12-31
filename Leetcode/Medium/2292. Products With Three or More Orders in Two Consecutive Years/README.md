---
Difficulty: Medium
Date: 2025-07-29
---

# 2292. Products With Three or More Orders in Two Consecutive Years

## Problem Understanding

This problem asks us to find products that were ordered at least 3 times in each of two consecutive years. We need to:

1. Count how many times each product was ordered in each year
2. Find products that have at least 3 orders in a year
3. Check if any product has at least 3 orders in two consecutive years

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `DISTINCT` to eliminate duplicates.
