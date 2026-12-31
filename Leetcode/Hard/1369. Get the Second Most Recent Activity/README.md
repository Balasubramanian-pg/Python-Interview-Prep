---
Difficulty: Hard
Date: 2025-07-29
---

# 1369. Get the Second Most Recent Activity

## Problem Overview

We need to:

1. Return the second most recent activity for each user (based on startDate)
2. If a user has only one activity, return that activity

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.
