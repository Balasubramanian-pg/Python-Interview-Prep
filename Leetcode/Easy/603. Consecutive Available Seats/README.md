---
Difficulty: Easy
Date: 2025-07-29
---

# 603. Consecutive Available Seats

Status: Not started
Difficulty: Easy
Category: Self Join
Sub Category:
  - Lag & Lead
Question Link: https://leetcode.com/problems/consecutive-available-seats
**Description**

Table: `Cinema`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
