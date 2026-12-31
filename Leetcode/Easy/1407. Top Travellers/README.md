---
Difficulty: Easy
Date: 2025-07-29
---

# 1407. Top Travellers

## Calculating Distance Traveled by Each User

To solve this problem, I need to calculate the total distance traveled by each user, including users with no rides (who should show 0 distance), and sort the results appropriately.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
