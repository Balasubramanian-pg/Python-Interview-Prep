---
Difficulty: Easy
Date: 2025-07-29
---

# 619. Biggest Single Number

## Finding the Largest Single Number

To solve this problem, I need to identify numbers that appear exactly once in the table (single numbers) and then find the largest one among them. If no single numbers exist, I should return NULL.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT MAX(num) AS num
FROM (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(*) = 1
) AS SingleNumbers;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
