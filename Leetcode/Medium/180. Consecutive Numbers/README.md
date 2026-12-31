---
Difficulty: Medium
Date: 2025-07-29
---

# 180. Consecutive Numbers

## Problem Statement

The goal is to find all numbers that appear at least three times consecutively in the `Logs` table.

## Example

### Input

**Logs Table:**

| id | num |
|----|-----|
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |

### Output

| ConsecutiveNums |
|-----------------|
| 1               |

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.
