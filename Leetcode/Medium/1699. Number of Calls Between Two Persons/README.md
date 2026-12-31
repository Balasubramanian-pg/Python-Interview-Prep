---
Difficulty: Medium
Date: 2025-07-29
---

# 1699. Number of Calls Between Two Persons

## Problem Summary

We need to:

1. Report the number of calls and the total call duration between each pair of distinct persons
2. Ensure person1 < person2 for each pair
3. Count calls in both directions as part of the same pair

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END AS person1,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END AS person2,
    COUNT(*) AS call_count,
    SUM(duration) AS total_duration
FROM
    Calls
GROUP BY
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
