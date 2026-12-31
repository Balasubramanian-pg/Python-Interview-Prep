---
Difficulty: Medium
Date: 2025-07-29
---

# 2308. Arrange Table by Gender

## Problem Understanding

This problem asks us to rearrange the Genders table so that rows alternate between 'female', 'other', and 'male' in that specific order. Within each gender, the user_ids should be sorted in ascending order. The key aspects are:

1. The rows must follow the pattern: female, other, male, female, other, male, ...
2. For each gender, the user_ids must be in ascending order
3. The table has an equal number of each gender category

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
(SELECT *, ROW_NUMBER() OVER (ORDER BY user_id) AS row_num
 FROM Genders
 WHERE gender = 'female')
UNION ALL
(SELECT *, ROW_NUMBER() OVER (ORDER BY user_id) AS row_num
 FROM Genders
 WHERE gender = 'other')
UNION ALL
(SELECT *, ROW_NUMBER() OVER (ORDER BY user_id) AS row_num
 FROM Genders
 WHERE gender = 'male')
ORDER BY row_num,
         CASE gender
           WHEN 'female' THEN 1
           WHEN 'other' THEN 2
           WHEN 'male' THEN 3
         END
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
