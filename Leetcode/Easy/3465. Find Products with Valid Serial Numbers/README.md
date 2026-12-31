---
Difficulty: Easy
Date: 2025-07-29
---

# 3465. Find Products with Valid Serial Numbers

## Valid Serial Number Identification in Product Descriptions

## Overview

> [!NOTE]  
> This problem requires identifying products containing valid serial numbers in their descriptions using precise pattern matching with regular expressions.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The products table contains product information including descriptions that may contain serial numbers.

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT product_id, product_name, description
FROM products
WHERE description LIKE '%SN____-____%'
  AND LENGTH(SUBSTRING_INDEX(SUBSTRING_INDEX(description, 'SN', -1), '-', 1)) = 5
  AND LENGTH(SUBSTRING_INDEX(SUBSTRING_INDEX(description, '-', -1), ' ', 1)) = 4
ORDER BY product_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
