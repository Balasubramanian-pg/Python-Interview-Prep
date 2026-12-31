---
Difficulty: Medium
Date: 2025-07-29
---

# 1990. Count the Number of Experiments

## Problem Understanding

This problem asks us to count experiments across all possible combinations of platforms (Android, IOS, Web) and experiment types (Reading, Sports, Programming). Importantly, we need to include all combinations in the output, even when there are zero experiments for a particular combination.

Let's build this solution incrementally.

## Step 1: Create cross join of all platform-experiment combinations

```SQL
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
```

Explanation: First, we create two Common Table Expressions (CTEs) to enumerate all possible platforms and experiment types. Then we use a CROSS JOIN to create every possible combination of platform and experiment type.

## Step 2: Count experiments for each combination

```SQL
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

Explanation: We LEFT JOIN our AllCombinations table with the actual Experiments table. This ensures we keep all combinations even when there are no matching experiments. We then use COUNT to count the experiments for each combination.

## Solution

*Solution coming soon.*
