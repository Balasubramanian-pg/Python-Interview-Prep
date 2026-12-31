---
Difficulty: Easy
Date: 2025-07-29
---

# 596. Classes With at Least 5 Students

## Finding Classes with At Least 5 Students

## Overview

> [!NOTE]  
> This problem demonstrates the use of GROUP BY with HAVING clause to filter aggregated results, and the importance of counting distinct values.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The courses table tracks student enrollments with a simple two-column structure.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT class FROM (
    SELECT class, COUNT(DISTINCT student) AS student_count
    FROM courses
    GROUP BY class
) AS temp
WHERE student_count >= 5;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
