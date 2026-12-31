---
Difficulty: Easy
Date: 2025-07-29
---

# 2985. Calculate Compressed Mean

Status: Not started
Difficulty: Easy
Pattern Group: Arithmetic
Category: Round
Question Link: https://leetcode.com/problems/calculate-compressed-mean
**Description**

Table: `Orders`

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT
    -- Divide total items by total orders to get the average
    CAST(SUM(item_count * order_occurrences) AS DECIMAL) / SUM(order_occurrences) AS raw_average
FROM Orders;
-- This performs the division of total items by total orders.
-- Casting to DECIMAL ensures that we get a decimal result for the average.
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
