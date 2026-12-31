---
Difficulty: Easy
Date: 2025-07-29
---

# 1435. Create a Session Bar Chart

Status: Not started
Difficulty: Easy
Sub Category:
  - Union
Question Link: https://leetcode.com/problems/create-a-session-bar-chart
**Description**

Table: `Sessions`

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets.

### Reference SQL Solution

```sql
SELECT
    '[0-5>' AS bin,
    COUNT(*) AS total
FROM
    Sessions
WHERE
    duration < 300

UNION

SELECT
    '[5-10>' AS bin,
    COUNT(*) AS total
FROM
    Sessions
WHERE
    duration >= 300 AND duration < 600

UNION

SELECT
    '[10-15>' AS bin,
    COUNT(*) AS total
FROM
    Sessions
WHERE
    duration >= 600 AND duration < 900

UNION

SELECT
    '15 or more' AS bin,
    COUNT(*) AS total
FROM
    Sessions
WHERE
    duration >= 900;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
