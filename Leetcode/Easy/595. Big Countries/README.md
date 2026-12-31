---
Difficulty: Easy
Date: 2025-07-29
---

# 595. Big Countries

## Identifying Big Countries (Conditional Select with OR)

## Overview

> [!NOTE]  
> This problem demonstrates the use of OR operator in SQL WHERE clauses to select records that meet at least one of multiple criteria.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The World table contains comprehensive country data with numeric metrics for area and population.

## Solution

### Approach

The reference SQL query solves this problem using `UNION` to combine result sets.

### Reference SQL Solution

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
UNION
SELECT name, population, area
FROM World
WHERE population >= 25000000;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
