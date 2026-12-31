---
Difficulty: Medium
Date: 2025-07-29
---

# 3497. Analyze Subscription Conversion

## Problem Statement

A subscription service wants to analyze user behavior patterns. The company offers a 7-day free trial, after which users can subscribe to a paid plan or cancel. The goal is to:

1. Find users who converted from a free trial to a paid subscription.
2. Calculate each user's average daily activity duration during their free trial period (rounded to 2 decimal places).
3. Calculate each user's average daily activity duration during their paid subscription period (rounded to 2 decimal places).

The result should be a table ordered by `user_id` in ascending order.

## Example

### Input

**UserActivity Table:**

| user_id | activity_date | activity_type | activity_duration |
|---------|---------------|---------------|-------------------|
| 1       | 2023-01-01    | free_trial    | 45                |
| 1       | 2023-01-02    | free_trial    | 30                |
| 1       | 2023-01-05    | free_trial    | 60                |
| 1       | 2023-01-10    | paid          | 75                |
| 1       | 2023-01-12    | paid          | 90                |
| 1       | 2023-01-15    | paid          | 65                |
| 2       | 2023-02-01    | free_trial    | 55                |
| 2       | 2023-02-03    | free_trial    | 25                |
| 2       | 2023-02-07    | free_trial    | 50                |
| 2       | 2023-02-10    | cancelled     | 0                 |
| 3       | 2023-03-05    | free_trial    | 70                |
| 3       | 2023-03-06    | free_trial    | 60                |
| 3       | 2023-03-08    | free_trial    | 80                |
| 3       | 2023-03-12    | paid          | 50                |
| 3       | 2023-03-15    | paid          | 55                |
| 3       | 2023-03-20    | paid          | 85                |
| 4       | 2023-04-01    | free_trial    | 40                |
| 4       | 2023-04-03    | free_trial    | 35                |
| 4       | 2023-04-05    | paid          | 45                |
| 4       | 2023-04-07    | cancelled     | 0                 |

### Output

| user_id | trial_avg_duration | paid_avg_duration |
|---------|--------------------|-------------------|
| 1       | 45.00              | 76.67             |
| 3       | 70.00              | 63.33             |
| 4       | 37.50              | 45.00             |

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH converting_users AS (
    SELECT DISTINCT user_id
    FROM UserActivity
    WHERE activity_type = 'paid'
    AND user_id IN (
        SELECT DISTINCT user_id
        FROM UserActivity
        WHERE activity_type = 'free_trial'
    )
),

trial_avg AS (
    SELECT
        user_id,
        ROUND(AVG(activity_duration), 2) AS trial_avg_duration
    FROM UserActivity
    WHERE activity_type = 'free_trial'
    GROUP BY user_id
),

paid_avg AS (
    SELECT
        user_id,
        ROUND(AVG(activity_duration), 2) AS paid_avg_duration
    FROM UserActivity
    WHERE activity_type = 'paid'
    GROUP BY user_id
)

SELECT
    c.user_id,
    t.trial_avg_duration,
    p.paid_avg_duration
FROM
    converting_users c
JOIN
    trial_avg t ON c.user_id = t.user_id
JOIN
    paid_avg p ON c.user_id = p.user_id
ORDER BY
    c.user_id ASC;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
