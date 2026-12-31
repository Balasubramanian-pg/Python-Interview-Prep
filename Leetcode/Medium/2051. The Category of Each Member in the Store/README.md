---
Difficulty: Medium
Date: 2025-07-29
---

# 2051. The Category of Each Member in the Store

## Problem Understanding

This problem asks us to categorize store members based on their conversion rate:

1. Diamond: conversion rate ≥ 80
2. Gold: 50 ≤ conversion rate < 80
3. Silver: conversion rate < 50
4. Bronze: never visited the store

The conversion rate is calculated as: (100 × total purchases) / total visits.

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic.

### Reference SQL Solution

```sql
WITH MemberStats AS (
    SELECT
        m.member_id,
        m.name,
        COUNT(v.visit_id) AS total_visits,
        COUNT(p.visit_id) AS total_purchases
    FROM Members m
    LEFT JOIN Visits v ON m.member_id = v.member_id
    LEFT JOIN Purchases p ON v.visit_id = p.visit_id
    GROUP BY m.member_id, m.name
)
SELECT
    member_id,
    name,
    CASE
        WHEN total_visits = 0 THEN 'Bronze'
        WHEN (100.0 * total_purchases / total_visits) >= 80 THEN 'Diamond'
        WHEN (100.0 * total_purchases / total_visits) >= 50 THEN 'Gold'
        ELSE 'Silver'
    END AS category
FROM MemberStats
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Check rounding precision and guard against division by zero on empty groups.
