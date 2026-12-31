---
Difficulty: Medium
Date: 2025-07-29
---

# 3140. Consecutive Available Seats II

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - MIN & MAX
Question Link: https://leetcode.com/problems/consecutive-available-seats-ii
**Description**

Table: `Cinema`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH free_seats AS (
    SELECT 
        seat_id,
        seat_id - ROW_NUMBER() OVER (ORDER BY seat_id) AS grp
    FROM 
        Cinema
    WHERE 
        free = 1
),
seat_groups AS (
    SELECT 
        MIN(seat_id) AS first_seat_id,
        MAX(seat_id) AS last_seat_id,
        COUNT(*) AS consecutive_seats_len
    FROM 
        free_seats
    GROUP BY 
        grp
),
max_consecutive AS (
    SELECT 
        MAX(consecutive_seats_len) AS max_len
    FROM 
        seat_groups
)

SELECT 
    first_seat_id,
    last_seat_id,
    consecutive_seats_len
FROM 
    seat_groups
WHERE 
    consecutive_seats_len = (SELECT max_len FROM max_consecutive)
ORDER BY 
    first_seat_id;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
