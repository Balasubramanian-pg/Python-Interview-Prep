---
Difficulty: Easy
Date: 2025-07-29
---

# 3053. Classifying Triangles by Lengths

## Triangle Classification by Side Lengths

## Overview

> [!NOTE]  
> This problem demonstrates how to classify triangles based on their side lengths while first validating they can form a valid triangle.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Triangles table contains three side lengths that may or may not form valid triangles.

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
  CASE
    WHEN NOT (A + B > C AND A + C > B AND B + C > A) THEN 'Not A Triangle'
    WHEN A = B AND B = C THEN 'Equilateral'
    WHEN (A = B AND B != C) OR (A = C AND C != B) OR (B = C AND C != A) THEN 'Isosceles'
    ELSE 'Scalene'
  END AS triangle_type
FROM Triangles;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
