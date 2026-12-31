---
Difficulty: Medium
Date: 2025-07-29
---

# 3054. Binary Tree Nodes

Status: Not started
Difficulty: Easy
Sub Category:
  - Case
  - Order BY
Question Link: https://leetcode.com/problems/binary-tree-nodes
**Description**

Table: `Tree`

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
  N,
  CASE
    WHEN P IS NULL THEN 'Root'
    WHEN N IN (SELECT DISTINCT P FROM Tree WHERE P IS NOT NULL) THEN 'Inner'
    ELSE 'Leaf'
  END AS Type
FROM Tree
ORDER BY N;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
