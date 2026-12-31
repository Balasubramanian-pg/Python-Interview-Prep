---
Difficulty: Medium
Date: 2025-07-29
---

# 1107. New Users Daily Count

## Problem Analysis

We need to:

1. Find users' first login dates
2. Count users who first logged in on each date
3. Only include dates within 90 days from 2019-06-30
4. Return login_date and user_count

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
-- Step 1: Define date constraints
WITH date_parameters AS (
    SELECT
        '2019-06-30' AS today,
        DATE_SUB('2019-06-30', INTERVAL 90 DAY) AS earliest_date
),

-- Step 2: Find each user's first login date
first_logins AS (
    SELECT
        user_id,
        MIN(activity_date) AS login_date
    FROM Traffic
    WHERE activity = 'login'
    GROUP BY user_id
)

-- Step 3: Count users per date within the 90-day window
SELECT
    login_date,
    COUNT(*) AS user_count
FROM first_logins, date_parameters
WHERE login_date BETWEEN earliest_date AND today
GROUP BY login_date;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
