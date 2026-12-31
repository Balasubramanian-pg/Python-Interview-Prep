---
Difficulty: Medium
Date: 2025-07-29
---

# 1715. Count Apples and Oranges

## Problem Summary

We need to calculate the total number of apples and oranges in all boxes. If a box contains a chest, we also need to include the fruits in that chest in our count.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT
    b.box_id,
    b.chest_id,
    b.apple_count AS box_apples,
    b.orange_count AS box_oranges,
    c.apple_count AS chest_apples,
    c.orange_count AS chest_oranges
FROM
    Boxes b
LEFT JOIN
    Chests c ON b.chest_id = c.chest_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
