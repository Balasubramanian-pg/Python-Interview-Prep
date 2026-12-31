---
Difficulty: Easy
Date: 2025-07-29
---

# 1809. Ad-Free Sessions

## Problem Summary

We need to find all session IDs where no ads were shown to the customer during the session. A session has a start time and end time, and we need to check if any ads were shown to the customer within that time interval.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.
