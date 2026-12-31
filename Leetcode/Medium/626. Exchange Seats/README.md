---
Difficulty: Medium
Date: 2025-07-29
---

# 626. Exchange Seats

## Problem

Swap the seat `id` of every **two consecutive students**. If the total number of students is odd, the last student's `id` remains unchanged.

**Table:**
- **`Seat`**: `id` (`int`, PK), `student` (`varchar`)

**Output:**
Return `id` and `student`, ordered by `id ASC`.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    CASE
        WHEN id % 2 = 1 AND id = (SELECT MAX(id) FROM Seat) THEN id
        WHEN id % 2 = 1 THEN id + 1
        ELSE id - 1
    END AS id,
    student
FROM
    Seat
ORDER BY
    id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
