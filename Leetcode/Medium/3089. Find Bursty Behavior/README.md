---
Difficulty: Medium
Date: 2025-07-29
---

# 3089. Find Bursty Behavior

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/find-bursty-behavior
**Description**

Table: `Posts`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH WeeklyStats AS (
    -- Calculate total posts for each user in February
    SELECT
        user_id,
        COUNT(*) / 4.0 AS avg_weekly_posts  -- Divide by 4 since February has 4 weeks
    FROM Posts
    WHERE post_date BETWEEN '2024-02-01' AND '2024-02-28'
    GROUP BY user_id
),
Max7DayStats AS (
    -- Calculate the maximum number of posts in any 7-day period for each user
    SELECT
        p1.user_id,
        COUNT(*) AS max_7day_posts
    FROM Posts p1
    JOIN Posts p2
        ON p1.user_id = p2.user_id
        AND p1.post_date BETWEEN p2.post_date AND DATE_ADD(p2.post_date, INTERVAL 6 DAY)
    WHERE p1.post_date BETWEEN '2024-02-01' AND '2024-02-28'
    GROUP BY p1.user_id, p2.post_date
),
BurstyUsers AS (
    -- Identify users whose max 7-day post count is at least twice their average weekly post count
    SELECT
        ws.user_id,
        MAX(ms.max_7day_posts) AS max_7day_posts,
        ws.avg_weekly_posts
    FROM WeeklyStats ws
    JOIN Max7DayStats ms
        ON ws.user_id = ms.user_id
    GROUP BY ws.user_id, ws.avg_weekly_posts
    HAVING MAX(ms.max_7day_posts) >= 2 * ws.avg_weekly_posts
)

-- Final result: Return the users with bursty behavior sorted by user_id
SELECT
    user_id,
    max_7day_posts,
    avg_weekly_posts
FROM BurstyUsers
ORDER BY user_id;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
