---
Difficulty: Easy
Date: 2025-07-29
---

# 620. Not Boring Movies

## Non-Boring Movies with Odd IDs

## Overview

> [!NOTE]  
> This problem combines conditional filtering with sorting to identify interesting movies from a cinema database.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Cinema table contains movie metadata including a unique ID, title, description and rating.

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT id, movie, description, rating
FROM Cinema
WHERE id % 2 = 1 AND LOWER(description) != 'boring'
ORDER BY rating DESC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
