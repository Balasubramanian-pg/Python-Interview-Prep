---
Difficulty: Easy
Date: 2025-07-29
---

# 182. Duplicate Emails

## Finding Duplicate Emails

To solve this problem, I need to identify all email addresses that appear more than once in the Person table. Since it's guaranteed that the email field is not NULL, I can focus solely on counting occurrences of each email.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT email AS Email
FROM Person
GROUP BY email
HAVING COUNT(email) > 1;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
