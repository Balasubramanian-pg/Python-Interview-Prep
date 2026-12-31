---
Difficulty: Medium
Date: 2025-07-29
---

# 1132. Reported Posts II

## SQL Challenge: Calculating Average Daily Spam Removal Percentage

This problem requires us to calculate the average daily percentage of posts that were removed after being reported as spam. Let's break this down step by step to develop a comprehensive solution.

## Understanding the Problem

Before writing any SQL, I'll analyze what we need to calculate:

1. For each day, we need to find posts that were reported as spam
2. For those spam-reported posts, determine what percentage were eventually removed
3. Calculate the average of these daily percentages

The important points to note:

- We only care about posts reported as "spam" (not other reasons like "racism")
- A post counts as "removed" if it appears in the Removals table (regardless of removal date)
- We're calculating percentages per day, then averaging those percentages
- The final result should be rounded to 2 decimal places

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH DailySpamStats AS (
    SELECT
        a.action_date,
        COUNT(DISTINCT a.post_id) AS total_spam_reports,
        COUNT(DISTINCT r.post_id) AS removed_spam_reports
    FROM
        Actions a
        LEFT JOIN Removals r ON a.post_id = r.post_id
    WHERE
        a.action = 'report' AND a.extra = 'spam'
    GROUP BY
        a.action_date
),
DailyPercentages AS (
    SELECT
        (removed_spam_reports * 100.0 / total_spam_reports) AS daily_percent
    FROM
        DailySpamStats
)

SELECT
    ROUND(AVG(daily_percent), 2) AS average_daily_percent
FROM
    DailyPercentages
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
