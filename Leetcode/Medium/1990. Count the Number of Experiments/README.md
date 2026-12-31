---
Difficulty: Medium
Date: 2025-07-29
---

# 1990. Count the Number of Experiments

## Problem Understanding

This problem asks us to count experiments across all possible combinations of platforms (Android, IOS, Web) and experiment types (Reading, Sports, Programming). Importantly, we need to include all combinations in the output, even when there are zero experiments for a particular combination.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `UNION` to combine result sets.

### Reference SQL Solution

```sql
WITH Platforms AS (
    SELECT 'Android' AS platform
    UNION
    SELECT 'IOS'
    UNION
    SELECT 'Web'
),
ExperimentTypes AS (
    SELECT 'Reading' AS experiment_name
    UNION
    SELECT 'Sports'
    UNION
    SELECT 'Programming'
),
AllCombinations AS (
    SELECT p.platform, e.experiment_name
    FROM Platforms p
    CROSS JOIN ExperimentTypes e
)
SELECT
    a.platform,
    a.experiment_name,
    COUNT(e.experiment_id) AS num_experiments
FROM AllCombinations a
LEFT JOIN Experiments e
    ON a.platform = e.platform
    AND a.experiment_name = e.experiment_name
GROUP BY a.platform, a.experiment_name
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
