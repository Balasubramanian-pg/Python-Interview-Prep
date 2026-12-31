---
Difficulty: Easy
Date: 2025-07-29
---

# 2072. The Winner University

## Problem Understanding

In plain English, we need to:

1. Count the number of "excellent students" (scoring 90% or more) from each university
2. Compare the counts to determine the winner
3. Return "New York University" if they have more excellent students
4. Return "California University" if they have more excellent students
5. Return "No Winner" if both have the same number of excellent students

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.
