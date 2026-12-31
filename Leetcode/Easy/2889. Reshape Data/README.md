# 2889. Reshape Data

## Problem

*(LeetCode 2889 — **Reshape Data: Pivot**)*

Given a pandas `DataFrame` named `weather` with columns `city`, `month`, and `temperature`, pivot the data so that each row represents a `month`, each column represents a `city`, and the cell values are the corresponding `temperature`.

## Solution

### Approach

Call `weather.pivot(index='month', columns='city', values='temperature')` to reshape long data to wide format.
