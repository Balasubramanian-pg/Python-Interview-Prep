---
Difficulty: Medium
Date: 2025-07-29
---

# 2020. Number of Accounts That Did Not Stream

## Problem Understanding

This problem asks us to find the number of accounts that:

1. Bought a subscription in 2021 (subscription started in 2021)
2. Did not have any stream session in 2021

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT COUNT(*) AS accounts_count
FROM Subscriptions
WHERE YEAR(start_date) = 2021 OR YEAR(end_date) = 2021 OR (start_date < '2021-01-01' AND end_date > '2021-12-31')
  AND account_id NOT IN (
    SELECT account_id
    FROM Streams
    WHERE YEAR(stream_date) = 2021
  )
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
