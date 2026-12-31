---
Difficulty: Easy
Date: 2025-07-29
---

# 3415. Find Products with Three Consecutive Digits

## Finding Products with Exactly Three Consecutive Digits

## Overview

> [!NOTE]  
> This problem requires identifying product names containing exactly three consecutive digits, not part of a longer digit sequence.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Products table contains product information with names that may include digit sequences.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- MySQL with word boundaries (may not work as expected)
SELECT product_id, name
FROM Products
WHERE name REGEXP '[[:<:]][0-9]{3}[[:>:]]'
ORDER BY product_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
