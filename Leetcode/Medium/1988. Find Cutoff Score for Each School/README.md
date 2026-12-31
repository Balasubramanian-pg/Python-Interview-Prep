---
Difficulty: Medium
Date: 2025-07-29
---

# 1988. Find Cutoff Score for Each School

## Problem Understanding

This problem asks us to:

1. Find the minimum score requirement for each school
2. This score must be from the Exam table
3. Every student meeting the requirement must be able to fit within the school's capacity
4. The score should maximize the number of potential students that can apply
5. If multiple scores satisfy these conditions, choose the smallest one
6. If it's impossible to determine the score, report -1

Let's build our solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation.
