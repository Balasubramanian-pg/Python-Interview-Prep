---
Difficulty: Medium
Date: 2025-07-29
---

# 2175. The Change in Global Rankings

## Problem Understanding

The problem involves two tables:

1. **TeamPoints**: Contains team_id, name, and points for national teams
2. **PointsChange**: Contains team_id and points_change values

We need to calculate how each team's global ranking changes after applying the points_change values.

Global ranking rules:

- Teams are ranked by points in descending order
- If two teams have the same points, they're sorted by name in lexicographical order

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.
