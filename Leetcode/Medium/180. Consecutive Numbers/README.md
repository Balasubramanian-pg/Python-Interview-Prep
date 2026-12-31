---
Difficulty: Medium
Date: 2025-07-29
---

# 180. Consecutive Numbers

## Problem Statement

The goal is to find all numbers that appear at least three times consecutively in the `Logs` table.

## Example

### Input

**Logs Table:**

| id | num |
|----|-----|
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |

### Output

| ConsecutiveNums |
|-----------------|
| 1               |

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT
    num AS ConsecutiveNums
FROM (
    SELECT
        num,
        id,
        LEAD(num, 1) OVER (ORDER BY id) AS next_num,
        LEAD(num, 2) OVER (ORDER BY id) AS next_next_num
    FROM
        Logs
) subquery
WHERE
    num = next_num
    AND num = next_next_num;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
