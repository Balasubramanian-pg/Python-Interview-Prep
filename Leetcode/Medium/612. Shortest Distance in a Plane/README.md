---
Difficulty: Medium
Date: 2025-07-29
---

# 612. Shortest Distance in a Plane

## Write your MySQL query statement below
SELECT ROUND(SQRT(POW(p1.x - p2.x, 2) + POW(p1.y - p2.y, 2)), 2) AS shortest
FROM
    Point2D AS p1
    JOIN Point2D AS p2 ON p1.x != p2.x OR p1.y != p2.y
ORDER BY 1
LIMIT 1;

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT ROUND(SQRT(POW(p1.x - p2.x, 2) + POW(p1.y - p2.y, 2)), 2) AS shortest
FROM Point2D p1
JOIN Point2D p2 ON p1.x != p2.x OR p1.y != p2.y
ORDER BY shortest
LIMIT 1;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
