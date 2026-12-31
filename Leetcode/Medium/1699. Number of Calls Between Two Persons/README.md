---
Difficulty: Medium
Date: 2025-07-29
---

# 1699. Number of Calls Between Two Persons

## Problem Summary

We need to:

1. Report the number of calls and the total call duration between each pair of distinct persons
2. Ensure person1 < person2 for each pair
3. Count calls in both directions as part of the same pair

Let's build the solution incrementally:

### Step 1: Transform the data to ensure person1 < person2

```SQL
SELECT
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END AS person1,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END AS person2,
    duration
FROM
    Calls;
```

Explanation: This query transforms the call data so that the smaller ID is always person1 and the larger ID is always person2, regardless of who initiated the call. This ensures we'll count calls in both directions as part of the same person pair.

### Step 2: Group and aggregate the results

```SQL
SELECT
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END AS person1,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END AS person2,
    COUNT(*) AS call_count,
    SUM(duration) AS total_duration
FROM
    Calls
GROUP BY
    person1, person2;
```

Explanation: Now we're grouping by the person pairs and counting the number of calls and summing up the total duration. However, this query isn't quite right because we're trying to group by aliases (person1 and person2), which might not work in all SQL implementations.

### Step 3: Fix the grouping to use the full expressions

```SQL
SELECT
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END AS person1,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END AS person2,
    COUNT(*) AS call_count,
    SUM(duration) AS total_duration
FROM
    Calls
GROUP BY
    CASE WHEN from_id < to_id THEN from_id ELSE to_id END,
    CASE WHEN from_id < to_id THEN to_id ELSE from_id END;
```

Explanation: We've adjusted the GROUP BY clause to use the same expressions as in the SELECT statement. This ensures the grouping works correctly across different SQL implementations.

## Solution

*Solution coming soon.*
