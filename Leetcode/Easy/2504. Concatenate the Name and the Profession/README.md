---
Difficulty: Easy
Date: 2025-07-29
---

# 2504. Concatenate the Name and the Profession

Status: Not started
Difficulty: Easy
Category: Concat
Question Link: https://leetcode.com/problems/concatenate-the-name-and-the-profession
**Description**

Table: `Person`

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    person_id,
    -- Combine the parts and name the resulting column 'name'
    CONCAT(name, '(', LEFT(profession, 1), ')') AS name
FROM Person;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
