---
Difficulty: Hard
Date: 2025-07-29
---

# 601. Human Traffic of Stadium

## Problem

Display all records with **3 or more consecutive `id`s** where the number of visitors (`people`) is **at least 100** for each record.

**Table:**
- **`Stadium`**: `id` (`int`, PK), `visit_date` (`date`), `people` (`int`)

**Output:**
Return `id`, `visit_date`, and `people`, ordered by `visit_date ASC`.

## Solution

### Approach

Filter rows with `people >= 100`, apply the gaps-and-islands trick (`id - ROW_NUMBER()`), and keep islands with at least 3 rows.

### Reference SQL Solution

```sql
WITH Filtered AS (
    SELECT
        id,
        visit_date,
        people,
        id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM Stadium
    WHERE people >= 100
),
Counts AS (
    SELECT
        id,
        visit_date,
        people,
        COUNT(*) OVER (PARTITION BY grp) AS grp_cnt
    FROM Filtered
)
SELECT id, visit_date, people
FROM Counts
WHERE grp_cnt >= 3
ORDER BY visit_date ASC;
```

### Edge Cases & Review Notes

- `id - ROW_NUMBER()` is constant for consecutive `id`s.
- Order output by `visit_date ASC`.
