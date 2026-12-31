---
Difficulty: Medium
Date: 2025-07-29
---

# 1459. Rectangles Area

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/rectangles-area
**Description**

Table: `Points`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    p1.id AS p1,
    p2.id AS p2,
    ABS(p1.x_value - p2.x_value) * ABS(p1.y_value - p2.y_value) AS area
FROM
    Points p1
JOIN
    Points p2 ON p1.id < p2.id
WHERE
    p1.x_value != p2.x_value AND p1.y_value != p2.y_value
ORDER BY
    area DESC,
    p1 ASC,
    p2 ASC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
