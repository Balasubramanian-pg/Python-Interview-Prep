---
Difficulty: Easy
Date: 2025-07-29
---

# 1571. Warehouse Manager

Status: Not started
Difficulty: Easy
Category: Join
Sub Category:
  - Group BY
Question Link: https://leetcode.com/problems/warehouse-manager
**Description**

Table: `Warehouse`

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    w.name AS warehouse_name,
    SUM(w.units * p.Width * p.Length * p.Height) AS volume
FROM
    Warehouse w
JOIN
    Products p ON w.product_id = p.product_id
GROUP BY
    w.name;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
