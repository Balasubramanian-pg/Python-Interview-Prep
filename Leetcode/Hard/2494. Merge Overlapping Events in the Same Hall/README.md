---
Difficulty: Hard
Date: 2025-07-29
---

# 2494. Merge Overlapping Events in the Same Hall

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/merge-overlapping-events-in-the-same-hall
**Description**

Table: `HallEvents`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH OrderedEvents AS (
    SELECT
        hall_id,
        start_day,
        end_day
    FROM HallEvents
    ORDER BY hall_id, start_day
),
EventGroups AS (
    SELECT
        hall_id,
        start_day,
        end_day,
        MAX(end_day) OVER (PARTITION BY hall_id ORDER BY start_day ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS max_prev_end
    FROM OrderedEvents
),
GroupedIntervals AS (
    SELECT
        hall_id,
        start_day,
        end_day,
        -- Assign a group ID: a cumulative sum of the 'is_new_group' flag
        SUM(CASE
                -- A new group starts if current event starts after the max end of previous events
                WHEN start_day > max_prev_end OR max_prev_end IS NULL THEN 1
                ELSE 0
            END) OVER (PARTITION BY hall_id ORDER BY start_day) AS group_id
    FROM EventGroups
)
-- The GroupedIntervals CTE now has a group_id for each event.
-- All events within the same hall and group_id belong to the same merged interval.
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
