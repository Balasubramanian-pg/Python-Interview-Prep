---
Difficulty: Easy
Date: 2025-07-29
---

# 610. Triangle Judgement

## Triangle Judgement (Triangle Inequality Theorem)

## Overview

> [!NOTE]  
> This problem demonstrates the application of the triangle inequality theorem to determine if three given lengths can form a valid triangle.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Triangle table contains three integer columns representing potential triangle side lengths.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    x, y, z,
    CASE
        WHEN x + y <= z THEN 'No'
        WHEN x + z <= y THEN 'No'
        WHEN y + z <= x THEN 'No'
        ELSE 'Yes'
    END AS triangle
FROM Triangle;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
