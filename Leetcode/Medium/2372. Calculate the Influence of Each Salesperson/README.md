---
Difficulty: Medium
Date: 2025-07-29
---

# 2372. Calculate the Influence of Each Salesperson

Status: Not started
Difficulty: Intermediate
Category: Join
Sub Category:
  - Coalesce
Question Link: https://leetcode.com/problems/calculate-the-influence-of-each-salesperson
**Description**

Table: `Salesperson`

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT
    sp.salesperson_id,
    sp.name,
    COALESCE(SUM(s.price), 0) as total
FROM Salesperson sp
LEFT JOIN Customer c ON sp.salesperson_id = c.salesperson_id
LEFT JOIN Sales s ON c.customer_id = s.customer_id
GROUP BY sp.salesperson_id, sp.name
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
