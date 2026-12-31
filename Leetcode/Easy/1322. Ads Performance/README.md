---
Difficulty: Easy
Date: 2025-07-29
---

# 1322. Ads Performance

## Problem Understanding

The problem asks us to:

1. Calculate CTR for each ad
2. CTR = (number of clicks / (number of clicks + number of views)) * 100
3. Round CTR to 2 decimal places
4. Sort by CTR (descending) then ad_id (ascending)
5. Ignore any actions with 'Ignored' status

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    ad_id,
    ROUND(
      IFNULL(
        COUNT(CASE WHEN action = 'Clicked' THEN 1 END) /
        COUNT(CASE WHEN action IN ('Clicked', 'Viewed') THEN 1 END) * 100,
        0
      ),
      2
    ) AS ctr
FROM Ads
GROUP BY ad_id
ORDER BY ctr DESC, ad_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
