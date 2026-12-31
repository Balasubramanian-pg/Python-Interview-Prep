---
Difficulty: Easy
Date: 2025-07-29
---

# 1757. Recyclable and Low Fat Products

## Recyclable and Low-Fat Products (Conditional Select)

## Overview

> [!NOTE]  
> This problem demonstrates basic filtering using WHERE clause with multiple conditions in SQL, specifically targeting ENUM type columns.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Products table uses ENUM types for categorical data (Y/N values), which are efficient for storage and querying.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT product_id
FROM Products
WHERE (low_fats = 'Y') AND (recyclable = 'Y');
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
