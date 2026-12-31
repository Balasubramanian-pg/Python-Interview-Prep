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
