---
Difficulty: Medium
Date: 2025-07-29
---

# 1445. Apples & Oranges

Status: Not started
Difficulty: Intermediate
Category: Aggregate Function
Sub Category:
  - Case
  - Group BY
  - Order BY
Question Link: https://leetcode.com/problems/apples-oranges
**Description**

Table: `Sales`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    sale_date,
    SUM(IF(fruit = 'apples', sold_num, 0)) -
    SUM(IF(fruit = 'oranges', sold_num, 0)) AS diff
FROM
    Sales
GROUP BY
    sale_date
ORDER BY
    sale_date;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
