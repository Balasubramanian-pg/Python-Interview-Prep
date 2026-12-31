---
Difficulty: Easy
Date: 2025-07-29
---

# 2026. Low-Quality Problems

## Problem Understanding

This problem asks us to:

1. Calculate the like percentage for each problem (likes divided by total votes)
2. Find problems where this percentage is less than 60%
3. Return the problem IDs in ascending order

Let's break down the solution.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    problem_id,
    (likes * 100.0) / (likes + dislikes) AS like_percentage
FROM Problems
WHERE (likes * 100.0) / (likes + dislikes) < 60
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
