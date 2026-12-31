---
Difficulty: Easy
Date: 2025-07-29
---

# 3198. Find Cities in Each State

## Combining Cities by State with String Aggregation

## Overview

> [!NOTE]  
> This problem demonstrates how to aggregate multiple string values into a single comma-separated list grouped by a category.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The cities table contains a simple mapping of cities to their respective states.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- MySQL example
SELECT
    state,
    GROUP_CONCAT(CONCAT(state_abbr, ' - ', city) ORDER BY city SEPARATOR '; ') AS cities
FROM cities
JOIN states USING (state)
GROUP BY state
ORDER BY state;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
