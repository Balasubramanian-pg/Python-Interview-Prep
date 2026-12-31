---
Difficulty: Hard
Date: 2025-07-29
---

# 2995. Viewers Turned Streamers

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Left Outer Join
Question Link: https://leetcode.com/problems/viewers-turned-streamers
**Description**

Table: `Sessions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH RankedSessions AS ( ... ), -- from step 1
UsersStartingAsViewer AS ( ... ) -- from step 2
SELECT
    s.user_id,
    -- Count the number of Streamer sessions for these users
    COUNT(s.session_id) AS sessions_count
FROM Sessions s -- Start with all sessions
JOIN UsersStartingAsViewer u ON s.user_id = u.user_id -- Join to include only users from our list
WHERE s.session_type = 'Streamer' -- Keep only the Streamer sessions
GROUP BY s.user_id;
-- This counts the number of 'Streamer' sessions for each user who started with a 'Viewer' session.
-- Users who started as 'Viewer' but had no 'Streamer' sessions will not appear in the result of the JOIN + WHERE s.session_type = 'Streamer', which is correct according to the example.
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
