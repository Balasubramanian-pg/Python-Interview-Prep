---
Difficulty: Medium
Date: 2025-07-29
---

# 2978. Symmetric Coordinates

Status: Not started
Difficulty: Intermediate
Pattern Group: Selection Based on Calculation
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/symmetric-coordinates
**Description**

Table: `Coordinates`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT
    c1.X, -- Select X from the first coordinate in the pair
    c1.Y  -- Select Y from the first coordinate in the pair
FROM Coordinates c1
JOIN Coordinates c2 ON c1.X = c2.Y AND c1.Y = c2.X
WHERE c1.X <= c1.Y; -- Filter to keep only pairs where the first coordinate satisfies X <= Y
-- This selects the (X, Y) from the first half of each symmetric pair, but only if X <= Y for that coordinate.
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
