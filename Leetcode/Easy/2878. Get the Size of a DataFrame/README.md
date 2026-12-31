---
Difficulty: Easy
Date: 2025-07-29
---

# 2878. Get the Size of a DataFrame

## Problem

Given a pandas `DataFrame` named `players`, return its dimensions as a two-element list `[number_of_rows, number_of_columns]`.

## Solution

### Approach

Read the `(rows, cols)` tuple from `players.shape` and convert it to a Python `list`.
