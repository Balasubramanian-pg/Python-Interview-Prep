---
Difficulty: Easy
Date: 2025-07-29
---

# 1241. Number of Comments per Post

Status: Not started
Difficulty: Easy
Category: Join
Sub Category:
  - Group BY
  - Order BY
Question Link: https://leetcode.com/problems/number-of-comments-per-post
**Description**

Table: `Submissions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
WITH t AS (
    SELECT DISTINCT s1.sub_id AS post_id, s2.sub_id AS sub_id
    FROM Submissions AS s1
    LEFT JOIN Submissions AS s2
        ON s1.sub_id = s2.parent_id
    WHERE s1.parent_id IS NULL
)
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
