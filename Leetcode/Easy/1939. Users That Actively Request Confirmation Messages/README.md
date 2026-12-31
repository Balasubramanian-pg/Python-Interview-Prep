---
Difficulty: Easy
Date: 2025-07-29
---

# 1939. Users That Actively Request Confirmation Messages

## Problem Understanding

This problem asks us to find users who requested confirmation messages twice within a 24-hour window. We need to:

1. Look at the Confirmations table
2. Find pairs of records for the same user
3. Check if these pairs are within 24 hours of each other
4. Return the user_ids that meet this condition

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT DISTINCT c1.user_id
FROM Confirmations c1
JOIN Confirmations c2 ON c1.user_id = c2.user_id
WHERE c1.time_stamp < c2.time_stamp
  AND TIMESTAMPDIFF(SECOND, c1.time_stamp, c2.time_stamp) <= 24*60*60
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
