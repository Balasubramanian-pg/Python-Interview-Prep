---
Difficulty: Medium
Date: 2025-07-29
---

# 2175. The Change in Global Rankings

## Problem Understanding

The problem involves two tables:

1. **TeamPoints**: Contains team_id, name, and points for national teams
2. **PointsChange**: Contains team_id and points_change values

We need to calculate how each team's global ranking changes after applying the points_change values.

Global ranking rules:

- Teams are ranked by points in descending order
- If two teams have the same points, they're sorted by name in lexicographical order

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH OriginalRanking AS (
    SELECT
        team_id,
        name,
        points,
        ROW_NUMBER() OVER (ORDER BY points DESC, name ASC) AS original_rank
    FROM TeamPoints
),
NewRanking AS (
    SELECT
        tp.team_id,
        tp.name,
        tp.points + pc.points_change AS new_points,
        ROW_NUMBER() OVER (ORDER BY (tp.points + pc.points_change) DESC, tp.name ASC) AS new_rank
    FROM TeamPoints tp
    JOIN PointsChange pc ON tp.team_id = pc.team_id
)
SELECT
    nr.team_id,
    nr.name,
    or.original_rank - nr.new_rank AS rank_diff
FROM NewRanking nr
JOIN OriginalRanking or ON nr.team_id = or.team_id
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
