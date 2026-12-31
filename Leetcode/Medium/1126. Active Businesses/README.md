---
Difficulty: Medium
Date: 2025-07-29
---

# 1126. Active Businesses

## Write your MySQL query statement below
SELECT business_id
FROM
    EVENTS AS t1
    JOIN (
        SELECT
            event_type,
            AVG(occurences) AS occurences
        FROM EVENTS
        GROUP BY event_type
    ) AS t2
        ON t1.event_type = t2.event_type
WHERE t1.occurences > t2.occurences
GROUP BY business_id
HAVING COUNT(1) > 1;

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
WITH BusinessEventComparison AS (
    SELECT
        business_id,
        event_type,
        occurrences,
        AVG(occurrences) OVER (PARTITION BY event_type) AS avg_occurrences,
        CASE
            WHEN occurrences > AVG(occurrences) OVER (PARTITION BY event_type) THEN 1
            ELSE 0
        END AS above_average
    FROM Events
)

SELECT
    business_id
FROM
    BusinessEventComparison
WHERE
    above_average = 1
GROUP BY
    business_id
HAVING
    COUNT(*) > 1;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
