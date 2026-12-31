---
Difficulty: Easy
Date: 2025-07-29
---

# 1890. The Latest Login in 2020

## Finding Latest User Logins in 2020

To solve this problem, I need to identify the most recent login timestamp for each user in the year 2020, excluding users who didn't log in during that year.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    user_id,
    MAX(time_stamp) AS last_stamp
FROM
    Logins
WHERE
    YEAR(time_stamp) = 2020
GROUP BY
    user_id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
