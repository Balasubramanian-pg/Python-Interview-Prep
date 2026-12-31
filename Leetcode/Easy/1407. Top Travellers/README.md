---
Difficulty: Easy
Date: 2025-07-29
---

# 1407. Top Travellers

## Calculating Distance Traveled by Each User

To solve this problem, I need to calculate the total distance traveled by each user, including users with no rides (who should show 0 distance), and sort the results appropriately.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    u.name,
    COALESCE(SUM(r.distance), 0) AS travelled_distance
FROM
    Users u
LEFT JOIN
    Rides r ON u.id = r.user_id
GROUP BY
    u.id, u.name
ORDER BY
    travelled_distance DESC,
    name ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
