---
Difficulty: Easy
Date: 2025-07-29
---

# 1113. Reported Posts

## Problem

Find the number of **distinct posts** reported on **`2019-07-04`** (yesterday relative to `2019-07-05`), grouped by report reason (`extra` column where `action = 'report'` and `extra IS NOT NULL`).

**Table:**
- **`Actions`**: `user_id` (`int`), `post_id` (`int`), `action_date` (`date`), `action` (`enum('view', 'like', 'reaction', 'comment', 'report', 'share')`), `extra` (`varchar`)

**Output:**
Return `report_reason` and `report_count` in any order.

## Solution

### Approach

Filter `Actions` to `action_date = '2019-07-04'`, `action = 'report'`, and `extra IS NOT NULL`, then group by `extra` and count distinct `post_id`s.

### Reference SQL Solution

```sql
SELECT
    extra AS report_reason,
    COUNT(DISTINCT post_id) AS report_count
FROM Actions
WHERE action_date = '2019-07-04'
  AND action = 'report'
  AND extra IS NOT NULL
GROUP BY extra;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT post_id)` because the same post can be reported multiple times.
- Exclude rows where `extra IS NULL`.
