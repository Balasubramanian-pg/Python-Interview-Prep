---
Difficulty: Medium
Date: 2025-07-29
---

# 1440. Evaluate Boolean Expression

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Case
**Description**

Table `Variables`:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    e.left_operand,
    e.operator,
    e.right_operand,
    CASE
        WHEN e.operator = '>' AND v1.value > v2.value THEN 'true'
        WHEN e.operator = '<' AND v1.value < v2.value THEN 'true'
        WHEN e.operator = '=' AND v1.value = v2.value THEN 'true'
        ELSE 'false'
    END AS value
FROM
    Expressions e
JOIN
    Variables v1 ON e.left_operand = v1.name
JOIN
    Variables v2 ON e.right_operand = v2.name
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
