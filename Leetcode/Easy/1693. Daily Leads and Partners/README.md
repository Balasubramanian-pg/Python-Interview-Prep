---
Difficulty: Easy
Date: 2025-07-29
---

# 1693. Daily Leads and Partners

## Problem

For each `date_id` and `make_name`, count the number of **distinct `lead_id`s** and **distinct `partner_id`s**.

**Table:**
- **`DailySales`**: `date_id` (`date`), `make_name` (`varchar`), `lead_id` (`int`), `partner_id` (`int`)

**Output:**
Return `date_id`, `make_name`, `unique_leads`, and `unique_partners` in any order.

## Solution

### Approach

Group `DailySales` by `date_id` and `make_name`, counting distinct `lead_id` and distinct `partner_id`.

### Reference SQL Solution

```sql
SELECT
    date_id,
    make_name,
    COUNT(DISTINCT lead_id) AS unique_leads,
    COUNT(DISTINCT partner_id) AS unique_partners
FROM DailySales
GROUP BY date_id, make_name;
```

### Edge Cases & Review Notes

- Always use `COUNT(DISTINCT ...)` because duplicate pairs are allowed in `DailySales`.
- Result ordering is not constrained.
