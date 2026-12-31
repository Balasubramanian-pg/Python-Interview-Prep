---
Difficulty: Easy
Date: 2025-07-29
---

# 2082. The Number of Rich Customers

## Problem Understanding

In plain English, we need to:

1. Count how many unique customers have at least one bill with an amount strictly greater than 500
2. Return this count as "rich_count"

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT COUNT(DISTINCT customer_id) AS rich_count
FROM Store
WHERE amount > 500;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
