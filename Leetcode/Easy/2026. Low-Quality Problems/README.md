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

## Step 1: Calculate the like percentage for each problem

```SQL
SELECT
    problem_id,
    likes,
    dislikes,
    (likes * 100.0) / (likes + dislikes) AS like_percentage
FROM Problems
```

Explanation: We calculate the like percentage by dividing the number of likes by the total votes (likes + dislikes) and multiplying by 100. The `100.0` with a decimal point ensures we get floating-point division instead of integer division.

## Step 2: Filter for low-quality problems (like percentage < 60%)

```SQL
SELECT
    problem_id,
    (likes * 100.0) / (likes + dislikes) AS like_percentage
FROM Problems
WHERE (likes * 100.0) / (likes + dislikes) < 60
```

Explanation: We add a WHERE clause to filter for problems with a like percentage less than 60%.

## Step 3: Format the output as required

```SQL
SELECT problem_id
FROM Problems
WHERE (likes * 100.0) / (likes + dislikes) < 60
ORDER BY problem_id ASC
```

Explanation: We simplify the output to only include the problem_id column and add an ORDER BY clause to sort the results in ascending order.

## Solution

*Solution coming soon.*
