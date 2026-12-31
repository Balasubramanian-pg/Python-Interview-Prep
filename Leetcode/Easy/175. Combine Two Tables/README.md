---
Difficulty: Easy
Date: 2025-07-29
---

# 175. Combine Two Tables

## Problem Understanding
We need to retrieve the first name, last name, city, and state for each person in the Person table. If a person doesn't have an address in the Address table, we should return null for city and state.

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows.

### Reference SQL Solution

```sql
SELECT 
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM 
    Person p
LEFT JOIN 
    Address a ON p.personId = a.personId;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
