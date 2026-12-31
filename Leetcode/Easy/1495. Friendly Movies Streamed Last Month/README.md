---
Difficulty: Easy
Date: 2025-07-29
---

# 1495. Friendly Movies Streamed Last Month

Status: Not started
Difficulty: Easy
Category: Join
Sub Category:
  - Row Number ()
Question Link: https://leetcode.com/problems/friendly-movies-streamed-last-month
**Description**

Table: `TVProgram`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT DISTINCT c.title
FROM TVProgram t
JOIN Content c ON t.content_id = c.content_id
WHERE
    YEAR(t.program_date) = 2020
    AND MONTH(t.program_date) = 6
    AND c.Kids_content = 'Y'
    AND c.content_type = 'Movies';
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
