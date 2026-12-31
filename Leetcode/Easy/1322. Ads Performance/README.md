---
Difficulty: Easy
Date: 2025-07-29
---

# 1322. Ads Performance

## Problem Understanding

The problem asks us to:

1. Calculate CTR for each ad
2. CTR = (number of clicks / (number of clicks + number of views)) * 100
3. Round CTR to 2 decimal places
4. Sort by CTR (descending) then ad_id (ascending)
5. Ignore any actions with 'Ignored' status

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.
