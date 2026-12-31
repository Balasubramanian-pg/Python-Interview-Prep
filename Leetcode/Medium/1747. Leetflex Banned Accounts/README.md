---
Difficulty: Medium
Date: 2025-07-29
---

# 1747. Leetflex Banned Accounts

## Problem Summary

We need to find accounts that should be banned because they were logged in from two different IP addresses at the same time. This means we need to identify accounts where login/logout periods from different IP addresses overlap.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.
