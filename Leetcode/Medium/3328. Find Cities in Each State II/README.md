---
Difficulty: Medium
Date: 2025-07-29
---

# 3328. Find Cities in Each State II

Status: Not started
Difficulty: Intermediate
Category: Conditional Select
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/find-cities-in-each-state-ii
**Description**

Table: `cities`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT 
    state, 
    GROUP_CONCAT(city ORDER BY city SEPARATOR ', ') AS cities,
    SUM(CASE WHEN LOWER(LEFT(city, 1)) = LOWER(LEFT(state, 1)) THEN 1 ELSE 0 END) AS matching_letter_count
FROM 
    cities
GROUP BY 
    state
HAVING 
    COUNT(*) >= 3 
    AND SUM(CASE WHEN LOWER(LEFT(city, 1)) = LOWER(LEFT(state, 1)) THEN 1 ELSE 0 END) >= 1
ORDER BY 
    matching_letter_count DESC, 
    state ASC;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
