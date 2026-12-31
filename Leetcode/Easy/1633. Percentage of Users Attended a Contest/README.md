---
Difficulty: Easy
Date: 2025-07-29
---

# 1633. Percentage of Users Attended a Contest

## Calculating Registration Percentages for Each Contest

To solve this problem, I need to calculate what percentage of total users registered for each contest, then format and order the results appropriately.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    r.contest_id,
    ROUND(COUNT(DISTINCT r.user_id) * 100.0 / (SELECT COUNT(DISTINCT user_id) FROM Users), 2) AS percentage
FROM
    Register r
GROUP BY
    r.contest_id
ORDER BY
    percentage DESC,
    r.contest_id ASC;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
