---
Difficulty: Easy
Date: 2025-07-29
---

# 2687. Bikes Last Time Used

## Problem

Find the **last time** each bike was used (latest `end_time` per `bike_number`).

**Table:**
- **`Bikes`**: `ride_id` (`int`, PK), `bike_number` (`varchar`), `start_time` (`datetime`), `end_time` (`datetime`)

**Output:**
Return `bike_number` and `end_time`, ordered by `end_time DESC`.

## Solution

### Approach

Group `Bikes` by `bike_number`, take `MAX(end_time) AS end_time`, and sort descending.

### Reference SQL Solution

```sql
SELECT
    bike_number,
    MAX(end_time) AS end_time
FROM Bikes
GROUP BY bike_number
ORDER BY end_time DESC;
```

### Edge Cases & Review Notes

- Sort by `end_time` in descending order (most recently used bikes first).
- Ensure each `bike_number` appears once.
