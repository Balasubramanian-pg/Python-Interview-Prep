---
Difficulty: Medium
Date: 2025-07-29
---

# 1454. Active Users

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/active-users
**Description**

Table: `Accounts`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH DailyLogins AS (
    -- Get distinct login dates for each user
    SELECT DISTINCT id, login_date
    FROM Logins
),
ConsecutiveCheck AS (
    -- Calculate consecutive login pattern
    SELECT
        id,
        login_date,
        DATE_SUB(
            login_date,
            INTERVAL ROW_NUMBER() OVER (PARTITION BY id ORDER BY login_date) DAY
        ) AS date_group
    FROM DailyLogins
)
SELECT DISTINCT a.id, a.name
FROM Accounts a
JOIN ConsecutiveCheck c ON a.id = c.id
GROUP BY a.id, a.name, c.date_group
HAVING COUNT(*) >= 5
ORDER BY a.id;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
