---
Difficulty: Easy
Date: 2025-07-29
---

# 1050. Actors and Directors Who Cooperated At Least Three Times

## Finding Actor-Director Pairs with At Least Three Collaborations

To solve this problem, I need to identify all unique pairs of actors and directors who have worked together at least three times. This requires counting the number of collaborations between each actor-director pair and filtering for those with three or more occurrences.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `HAVING` to filter aggregated groups.

### Reference SQL Solution

```sql
SELECT actor_id, director_id
FROM ActorDirector
GROUP BY actor_id, director_id
HAVING COUNT(*) >= 3;
```

### Edge Cases & Review Notes

- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
