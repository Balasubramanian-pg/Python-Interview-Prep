---
Difficulty: Medium
Date: 2025-07-29
---

# 1613. Find the Missing IDs

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - AND
Question Link: https://leetcode.com/problems/find-the-missing-ids
**Description**

Table: `Customers`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE t AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM t WHERE n < 100
)
SELECT n AS ids
FROM t
WHERE n < (SELECT MAX(customer_id) FROM Customers)
AND n NOT IN (SELECT customer_id FROM Customers)
ORDER BY ids;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
