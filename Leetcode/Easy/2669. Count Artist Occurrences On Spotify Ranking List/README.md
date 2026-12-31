---
Difficulty: Easy
Date: 2025-07-29
---

# 2669. Count Artist Occurrences On Spotify Ranking List

## Problem

Count how many times each artist appears on the Spotify ranking list.

**Table:**
- **`Spotify`**: `id` (`int`, PK), `track_name` (`varchar`), `artist` (`varchar`)

**Output:**
Return `artist` and `occurrences`, ordered by `occurrences DESC`, `artist ASC`.

## Solution

### Approach

Group `Spotify` by `artist`, count rows as `occurrences`, and sort by `occurrences DESC, artist ASC`.

### Reference SQL Solution

```sql
SELECT
    artist,
    COUNT(*) AS occurrences
FROM Spotify
GROUP BY artist
ORDER BY occurrences DESC, artist ASC;
```

### Edge Cases & Review Notes

- Include the secondary tie-breaker `artist ASC` for deterministic ordering.
- Use exact alias `occurrences`.
