---
Difficulty: Easy
Date: 2025-07-29
---

# 1821. Find Customers With Positive Revenue this Year

## Problem Understanding

This problem asks us to find customer_ids who had positive revenue specifically in the year 2021. We need to:

1. Filter the data to only include records from 2021
2. Further filter to include only customers with positive revenue
3. Return just the customer_id column

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT customer_id
FROM Customers
WHERE year = 2021 AND revenue > 0
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
