---
Difficulty: Easy
Date: 2025-07-29
---

# 1211. Queries Quality and Percentage

## Calculating Query Quality and Poor Query Percentage

To solve this problem, I need to calculate two metrics for each query_name:

1. **Quality**: The average of (rating/position) ratios for all queries of that name
2. **Poor Query Percentage**: The percentage of queries with rating < 3 for that query_name

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
SELECT
    query_name,
    ROUND(AVG(rating / position), 2) AS quality,
    ROUND(SUM(CASE WHEN rating < 3 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS poor_query_percentage
FROM
    Queries
GROUP BY
    query_name;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
