---
Difficulty: Medium
Date: 2025-07-29
---

# 2051. The Category of Each Member in the Store

## Problem Understanding

This problem asks us to categorize store members based on their conversion rate:

1. Diamond: conversion rate ≥ 80
2. Gold: 50 ≤ conversion rate < 80
3. Silver: conversion rate < 50
4. Bronze: never visited the store

The conversion rate is calculated as: (100 × total purchases) / total visits.

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic.
