---
Difficulty: Medium
Date: 2025-07-29
---

# 1285. Find the Start and End Number of Continuous Ranges

## Problem Understanding

We need to find continuous ranges of log_id values in the Logs table. For example:

- If we have log_ids 1, 2, 3 - this is one continuous range (1-3)
- If we have log_ids 7, 8 - this is another continuous range (7-8)
- If we have a single log_id 10 - this is a range of just one number (10-10)

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH Gaps AS (
    SELECT
        log_id,
        LEAD(log_id) OVER (ORDER BY log_id) AS next_id
    FROM Logs
),
StartPoints AS (
    SELECT log_id AS start_id
    FROM Logs
    WHERE log_id - 1 NOT IN (SELECT log_id FROM Logs)
),
EndPoints AS (
    SELECT log_id AS end_id
    FROM Logs
    WHERE log_id + 1 NOT IN (SELECT log_id FROM Logs)
)
SELECT s.start_id, e.end_id
FROM StartPoints s
JOIN EndPoints e ON s.start_id <= e.end_id
WHERE NOT EXISTS (
    SELECT 1
    FROM Logs l
    WHERE l.log_id > s.start_id AND l.log_id < e.end_id
    AND l.log_id + 1 NOT IN (SELECT log_id FROM Logs)
    AND l.log_id - 1 NOT IN (SELECT log_id FROM Logs)
)
ORDER BY s.start_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
