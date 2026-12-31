---
Difficulty: Medium
Date: 2025-07-29
---

# 3126. Server Utilization Time

Status: Not started
Difficulty: Intermediate
Pattern Group: Time Intelligence Questions
Category: Join
Sub Category:
  - Floor
Question Link: https://leetcode.com/problems/server-utilization-time
**Description**

Table: `Servers`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH paired_sessions AS (
    SELECT 
        s1.server_id,
        s1.status_time AS start_time,
        MIN(s2.status_time) AS stop_time
    FROM 
        Servers s1
    JOIN 
        Servers s2 
        ON s1.server_id = s2.server_id 
        AND s1.status_time < s2.status_time
        AND s1.session_status = 'start'
        AND s2.session_status = 'stop'
    GROUP BY 
        s1.server_id, s1.status_time
),
total_uptime AS (
    SELECT 
        SUM(TIMESTAMPDIFF(SECOND, start_time, stop_time)) / (24*60*60) AS total_days_decimal
    FROM 
        paired_sessions
)

SELECT 
    FLOOR(total_days_decimal) AS total_uptime_days
FROM 
    total_uptime;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
