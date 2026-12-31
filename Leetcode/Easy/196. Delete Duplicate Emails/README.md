---
Difficulty: Easy
Date: 2025-07-29
---

# 196. Delete Duplicate Emails

## Deleting Duplicate Emails (Keeping Smallest ID)

To solve this problem, I need to delete all duplicate email records from the Person table while keeping only one copy of each unique email - specifically the one with the smallest id.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
DELETE p1
FROM Person p1, Person p2
WHERE p1.email = p2.email AND p1.id > p2.id;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
