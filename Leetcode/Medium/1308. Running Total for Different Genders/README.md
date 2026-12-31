---
Difficulty: Medium
Date: 2025-07-29
---

# 1308. Running Total for Different Genders

## Problem Analysis

The task is to find the total score for each gender on each day, with results ordered by gender and day in ascending order. The key insight is that we need a running total of scores for each gender as the days progress.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    s1.gender,
    s1.day,
    SUM(s2.score_points) AS total
FROM
    Scores s1
    JOIN Scores s2 ON s1.gender = s2.gender AND s2.day <= s1.day
GROUP BY
    s1.gender, s1.day
ORDER BY
    s1.gender, s1.day;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
