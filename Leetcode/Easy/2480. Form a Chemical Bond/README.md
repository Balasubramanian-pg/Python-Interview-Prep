---
Difficulty: Easy
Date: 2025-07-29
---

# 2480. Form a Chemical Bond

Status: Not started
Difficulty: Easy
Sub Category:
  - Inner Join
Question Link: https://leetcode.com/problems/form-a-chemical-bond
**Description**

Table: `Elements`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities.

### Reference SQL Solution

```sql
SELECT
    e1.symbol AS metal,
    e2.symbol AS nonmetal
FROM Elements e1
INNER JOIN Elements e2 ON e1.type = 'Metal' AND e2.type = 'Nonmetal';
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
