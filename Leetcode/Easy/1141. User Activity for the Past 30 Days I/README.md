---
Difficulty: Easy
Date: 2025-07-29
---

# 1141. User Activity for the Past 30 Days I

## Finding Daily Active Users for 30 Days Ending 2019-07-27

To solve this problem, I need to count the number of distinct active users for each day in the 30-day period ending on 2019-07-27. A user is considered active on a day if they performed at least one activity on that day.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT
    activity_date AS day,
    COUNT(DISTINCT user_id) AS active_users
FROM
    Activity
WHERE
    activity_date BETWEEN DATE_SUB('2019-07-27', INTERVAL 29 DAY) AND '2019-07-27'
GROUP BY
    activity_date
HAVING
    COUNT(DISTINCT user_id) > 0;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
