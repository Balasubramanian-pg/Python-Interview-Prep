---
Difficulty: Hard
Date: 2025-07-29
---

# 3368. First Letter Capitalization

Status: Not started
Difficulty: Hard
Category: Concat
Question Link: https://leetcode.com/problems/first-letter-capitalization
Description  
Table:  
`user_content`

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    content_id,
    content_text AS original_text,
    CONCAT(
        UPPER(SUBSTRING(content_text, 1, 1)),
        LOWER(SUBSTRING(content_text FROM 2))
    ) AS converted_text
FROM user_content;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
