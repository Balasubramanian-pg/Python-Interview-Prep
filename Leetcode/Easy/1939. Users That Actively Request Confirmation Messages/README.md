---
Difficulty: Easy
Date: 2025-07-29
---

# 1939. Users That Actively Request Confirmation Messages

## Problem Understanding

This problem asks us to find users who requested confirmation messages twice within a 24-hour window. We need to:

1. Look at the Confirmations table
2. Find pairs of records for the same user
3. Check if these pairs are within 24 hours of each other
4. Return the user_ids that meet this condition

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.
