---
Difficulty: Hard
Date: 2025-07-29
---

# 1127. User Purchase Platform

## Write your MySQL query statement below
    WITH
        P AS (
            SELECT DISTINCT spend_date, 'desktop' AS platform FROM Spending
            UNION
            SELECT DISTINCT spend_date, 'mobile' FROM Spending
            UNION
            SELECT DISTINCT spend_date, 'both' FROM Spending
        ),
        T AS (
            SELECT
                user_id,
                spend_date,
                SUM(amount) AS amount,
                IF(COUNT(platform) = 1, platform, 'both') AS platform
            FROM Spending
            GROUP BY 1, 2
        )
    SELECT
        p.*,
        IFNULL(SUM(amount), 0) AS total_amount,
        COUNT(t.user_id) AS total_users
    FROM
        P AS p
        LEFT JOIN T AS t USING (spend_date, platform)
    GROUP BY 1, 2;

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH UserDailyPlatforms AS (
    SELECT
        user_id,
        spend_date,
        SUM(amount) AS total_amount,
        -- Classify user's platform usage for the day
        IF(COUNT(DISTINCT platform) = 1, MAX(platform), 'both') AS platform
    FROM Spending
    GROUP BY user_id, spend_date
),

AllPossibleCombinations AS (
    -- Generate all date-platform combinations
    SELECT
        d.spend_date,
        p.platform
    FROM (SELECT DISTINCT spend_date FROM Spending) d
    CROSS JOIN (
        SELECT 'desktop' AS platform
        UNION SELECT 'mobile'
        UNION SELECT 'both'
    ) p
)

-- Final aggregation with complete result set
SELECT
    c.spend_date,
    c.platform,
    IFNULL(SUM(u.total_amount), 0) AS total_amount,
    COUNT(u.user_id) AS total_users
FROM
    AllPossibleCombinations c
    LEFT JOIN UserDailyPlatforms u
        ON c.spend_date = u.spend_date
        AND c.platform = u.platform
GROUP BY
    c.spend_date,
    c.platform;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
