---
Difficulty: Hard
Date: 2025-07-29
---

# 571. Find Median Given Frequency of Numbers

## Problem

Find the **median** of all numbers in a dataset where each row specifies a value `num` and how many times (`frequency`) it appears. Round the result to **1 decimal place**.

**Table:**
- **`Numbers`**: `num` (`int`, PK), `frequency` (`int`)

**Output:**
Return `median`.

## Solution

### Approach

Compute cumulative frequencies from both directions (ascending and descending); a number contributes to the median if both cumulative sums are `>= total_count / 2`.
