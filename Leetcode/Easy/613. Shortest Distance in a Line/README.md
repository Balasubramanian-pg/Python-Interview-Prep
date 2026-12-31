---
Difficulty: Easy
Date: 2025-07-29
---

# 613. Shortest Distance in a Line

## Problem Analysis

We have a table called `Point` with a single column `x` that represents positions on the X-axis. We need to find the shortest distance between any two distinct points.

The distance between two points on a number line is simply the absolute difference between their coordinates: |x₁ - x₂|.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities.
