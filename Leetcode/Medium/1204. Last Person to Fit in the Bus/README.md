---
Difficulty: Medium
Date: 2025-07-29
---

# 1204. Last Person to Fit in the Bus

## Problem

People board a bus in ascending order of `turn`. The bus has a maximum weight limit of **1000**. Find the `person_name` of the **last person** who can board without exceeding the weight limit.

**Table:**
- **`Queue`**: `person_id` (`int`, PK), `person_name` (`varchar`), `weight` (`int`), `turn` (`int`)

**Output:**
Return `person_name`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CumulativeWeight AS (
    SELECT
        person_name,
        turn,
        SUM(weight) OVER (ORDER BY turn) AS running_total
    FROM
        Queue
)
SELECT
    person_name
FROM
    CumulativeWeight
WHERE
    running_total <= 1000
ORDER BY
    turn DESC
LIMIT 1;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
