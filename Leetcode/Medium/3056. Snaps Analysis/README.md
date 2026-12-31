---
Difficulty: Medium
Date: 2025-07-29
---

# 3056. Snaps Analysis

Status: Not started
Difficulty: Easy
Category: Conditional Select
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/snaps-analysis
**Description**

Table: `Activities`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    age_bucket,
    ROUND(send_time * 100.0 / (send_time + open_time), 2) AS send_perc,
    ROUND(open_time * 100.0 / (send_time + open_time), 2) AS open_perc
FROM (
    SELECT
        age_bucket,
        SUM(CASE WHEN activity_type = 'send' THEN time_spent ELSE 0 END) AS send_time,
        SUM(CASE WHEN activity_type = 'open' THEN time_spent ELSE 0 END) AS open_time
    FROM Activities AC
    JOIN Age A
      ON AC.user_id = A.user_id
    GROUP BY age_bucket
) AS t
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
