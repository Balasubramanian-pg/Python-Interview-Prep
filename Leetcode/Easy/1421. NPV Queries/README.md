---
Difficulty: Easy
Date: 2025-07-29
---

# 1421. NPV Queries

Status: Not started
Difficulty: Easy
Category: Join
Question Link: https://leetcode.com/problems/npv-queries
**Description**

Table: `NPV`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT
    q.id,
    q.year,
    IFNULL(n.npv, 0) AS npv
FROM
    Queries q
LEFT JOIN
    NPV n ON q.id = n.id AND q.year = n.year
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
