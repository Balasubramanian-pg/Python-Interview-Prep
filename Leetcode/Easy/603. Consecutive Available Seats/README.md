---
Difficulty: Easy
Date: 2025-07-29
---

# 603. Consecutive Available Seats

Status: Not started
Difficulty: Easy
Category: Self Join
Sub Category:
  - Lag & Lead
Question Link: https://leetcode.com/problems/consecutive-available-seats
**Description**

Table: `Cinema`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT c1.seat_id
FROM Cinema c1
LEFT JOIN Cinema c_prev ON c1.seat_id = c_prev.seat_id + 1
LEFT JOIN Cinema c_next ON c1.seat_id = c_next.seat_id - 1
WHERE c1.free = 1 AND (c_prev.free = 1 OR c_next.free = 1)
ORDER BY c1.seat_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
