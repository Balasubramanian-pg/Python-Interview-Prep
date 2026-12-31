---
Difficulty: Easy
Date: 2025-07-29
---

# 584. Find Customer Referee

## Finding Customers Not Referred by Customer ID 2

To solve this problem, I need to identify customers who were not referred by the customer with id = 2. This includes customers who were referred by someone else or not referred at all (referee_id is NULL).

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT name
FROM Customer
WHERE referee_id IS NULL OR referee_id != 2;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
