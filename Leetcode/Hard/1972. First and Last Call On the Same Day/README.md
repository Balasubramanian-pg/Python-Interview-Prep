---
Difficulty: Hard
Date: 2025-07-29
---

# 1972. First and Last Call On the Same Day

## Problem Understanding

This problem asks us to:

1. Find users whose first and last calls on any day were with the same person
2. Count a user as being in a call regardless of whether they were the caller or recipient
3. Return the IDs of these users

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH NormalizedCalls AS (
    SELECT caller_id AS user_id, recipient_id AS contact_id, call_time
    FROM Calls
    UNION ALL
    SELECT recipient_id AS user_id, caller_id AS contact_id, call_time
    FROM Calls
),
DailyCalls AS (
    SELECT
        user_id,
        DATE(call_time) AS call_date,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time) AS first_contact,
        FIRST_VALUE(contact_id) OVER(PARTITION BY user_id, DATE(call_time) ORDER BY call_time DESC) AS last_contact
    FROM NormalizedCalls
)
SELECT DISTINCT user_id
FROM DailyCalls
WHERE first_contact = last_contact
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
