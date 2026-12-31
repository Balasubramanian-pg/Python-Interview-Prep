---
Difficulty: Easy
Date: 2025-07-29
---

# 2377. Sort the Olympic Table

Status: Not started
Difficulty: Easy
Sub Category:
  - Order BY
Question Link: https://leetcode.com/problems/sort-the-olympic-table
**Description**

Table: `Olympic`

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    country,
    gold_medals,
    silver_medals,
    bronze_medals
FROM Olympic
ORDER BY
    gold_medals DESC,
    silver_medals DESC,
    bronze_medals DESC,
    country ASC
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
