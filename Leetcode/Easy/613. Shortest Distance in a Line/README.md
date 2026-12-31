---
Difficulty: Easy
Date: 2025-07-29
---

# 613. Shortest Distance in a Line

## Problem Analysis

We have a table called `Point` with a single column `x` that represents positions on the X-axis. We need to find the shortest distance between any two distinct points.

The distance between two points on a number line is simply the absolute difference between their coordinates: |x₁ - x₂|.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities.

### Reference SQL Solution

```sql
WITH PointPairs AS (
    SELECT p1.x AS x1, p2.x AS x2, ABS(p1.x - p2.x) AS distance
    FROM Point p1
    JOIN Point p2 ON p1.x < p2.x
)
SELECT MIN(distance) AS shortest
FROM PointPairs;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
