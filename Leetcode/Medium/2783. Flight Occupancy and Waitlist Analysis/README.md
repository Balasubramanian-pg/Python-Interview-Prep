---
Difficulty: Medium
Date: 2025-07-29
---

# 2783. Flight Occupancy and Waitlist Analysis

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/flight-occupancy-and-waitlist-analysis
**Description**

Table: `Flights`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation.
