---
Difficulty: Medium
Date: 2025-07-29
---

# 3124. Find Longest Calls

## Problem

Find the **3 longest incoming** calls and the **3 longest outgoing** calls. Format each call's duration as `HH:MM:SS`.

**Tables:**
- **`Contacts`**: `id` (`int`, PK), `first_name` (`varchar`), `last_name` (`varchar`)
- **`Calls`**: `contact_id` (`int`), `type` (`enum('incoming', 'outgoing')`), `duration` (`int`, seconds)

**Output:**
Return `first_name`, `type`, and `duration_formatted`, ordered by `type DESC`, `duration_formatted DESC`, `first_name DESC`.

## Solution

### Approach

Join `Calls` with `Contacts`, rank durations descending within each call `type` using `ROW_NUMBER()`, keep top 3 per type, and format duration as `HH:MM:SS`.

### Reference SQL Solution

```sql
WITH RankedCalls AS (
    SELECT
        ct.first_name,
        c.type,
        c.duration,
        ROW_NUMBER() OVER (PARTITION BY c.type ORDER BY c.duration DESC) AS rn
    FROM Calls c
    JOIN Contacts ct
      ON c.contact_id = ct.id
)
SELECT
    first_name,
    type,
    SEC_TO_TIME(duration) AS duration_formatted
FROM RankedCalls
WHERE rn <= 3
ORDER BY type DESC, duration_formatted DESC, first_name DESC;
```

### Edge Cases & Review Notes

- Use `SEC_TO_TIME(duration)` (or `TIME_FORMAT(SEC_TO_TIME(duration), '%H:%i:%s')`) for `HH:MM:SS` formatting.
- Verify the exact descending sort order: `type DESC, duration_formatted DESC, first_name DESC`.
