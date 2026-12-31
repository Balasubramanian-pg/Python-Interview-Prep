---
Difficulty: Medium
Date: 2025-07-29
---

# 2989. Class Performance

Status: Not started
Difficulty: Easy
Sub Category:
  - MIN & MAX
Question Link: https://leetcode.com/problems/class-performance
**Description**

Table: `Scores`

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    -- Calculate the absolute difference between the highest and lowest total scores
    ABS(MAX(assignment1 + assignment2 + assignment3) - MIN(assignment1 + assignment2 + assignment3)) AS difference_in_score
FROM Scores;
-- This calculates the difference between the maximum and minimum total scores and takes the absolute value.
-- The result column is named as required.
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
