# 2888. Reshape Data

## Problem

*(LeetCode 2888 — **Reshape Data: Concatenate**)*

Given two pandas `DataFrame`s `df1` and `df2` with identical columns (`student_id`, `name`, `age`), concatenate them vertically (row-wise) into a single `DataFrame`.

## Solution

### Approach

Use `pd.concat([df1, df2], ignore_index=True)` to stack both DataFrames vertically.
