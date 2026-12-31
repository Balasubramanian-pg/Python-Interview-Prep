---
Difficulty: Easy
Date: 2025-07-29
---

# 1809. Ad-Free Sessions

## Problem Summary

We need to find all session IDs where no ads were shown to the customer during the session. A session has a start time and end time, and we need to check if any ads were shown to the customer within that time interval.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT session_id
FROM Playback
WHERE session_id NOT IN (
    SELECT DISTINCT p.session_id
    FROM Playback p
    JOIN Ads a ON p.customer_id = a.customer_id
    WHERE a.timestamp BETWEEN p.start_time AND p.end_time
);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
