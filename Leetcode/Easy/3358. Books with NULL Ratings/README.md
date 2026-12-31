---
Difficulty: Easy
Date: 2025-07-29
---

# 3358. Books with NULL Ratings

## Identifying Unrated Books (NULL Handling)

## Overview

> [!NOTE]  
> This problem demonstrates proper handling of NULL values in SQL when filtering for records with missing data.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The books table contains book metadata including an optional rating field that may be NULL.

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT 
    book_id, 
    title, 
    author, 
    published_year
FROM books b
WHERE NOT EXISTS (
    SELECT 1 FROM books 
    WHERE book_id = b.book_id AND rating IS NOT NULL
)
ORDER BY book_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
