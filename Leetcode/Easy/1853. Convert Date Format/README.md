---
Difficulty: Easy
Date: 2025-07-29
---

# 1853. Convert Date Format

## Problem Understanding

This problem asks us to convert date values from the `Days` table into a specific string format:

- "day_name, month_name day, year"
- Example: "Tuesday, April 12, 2022"

We need to use SQL date formatting functions to achieve this.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT DATE_FORMAT(day, '%W, %M %d, %Y') AS day
FROM Days
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
