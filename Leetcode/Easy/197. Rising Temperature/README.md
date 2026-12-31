---
Difficulty: Easy
Date: 2025-07-29
---

# 197. Rising Temperature

Status: Not started
Difficulty: Easy
Question Link: https://leetcode.com/problems/rising-temperature/
Table: `Weather`

## Solution

### Approach

Self-join `Weather` where `DATEDIFF(w1.recordDate, w2.recordDate) = 1` and compare `w1.temperature > w2.temperature`.

### Reference SQL Solution

```sql
SELECT w1.id
FROM Weather w1
JOIN Weather w2
  ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;
```

### Edge Cases & Review Notes

- Do not assume rows are ordered or have no missing dates; use `DATEDIFF` rather than `LAG()` alone.
- Watch for `NULL` temperatures if test data permits them.
