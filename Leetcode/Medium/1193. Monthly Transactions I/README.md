---
Difficulty: Medium
Date: 2025-07-29
---

# 1193. Monthly Transactions I

## Problem

For each `month` (`YYYY-MM`) and `country`, report:
- `trans_count`: total number of transactions
- `approved_count`: number of transactions with `state = 'approved'`
- `trans_total_amount`: sum of all transaction amounts
- `approved_total_amount`: sum of approved transaction amounts

**Table:**
- **`Transactions`**: `id` (`int`, PK), `country` (`varchar`), `state` (`enum('approved', 'declined')`), `amount` (`int`), `trans_date` (`date`)

**Output:**
Return `month`, `country`, `trans_count`, `approved_count`, `trans_total_amount`, and `approved_total_amount` in any order.

## Solution

### Approach

Group `Transactions` by `DATE_FORMAT(trans_date, '%Y-%m')` and `country`, using conditional `SUM` for approved count and approved amount.

### Reference SQL Solution

```sql
SELECT
    DATE_FORMAT(trans_date, '%Y-%m') AS month,
    country,
    COUNT(*) AS trans_count,
    SUM(CASE WHEN state = 'approved' THEN 1 ELSE 0 END) AS approved_count,
    SUM(amount) AS trans_total_amount,
    SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_total_amount
FROM Transactions
GROUP BY month, country;
```

### Edge Cases & Review Notes

- Handle months/countries with zero approved transactions (returns `0`, not `NULL`, via `ELSE 0`).
- `country` can be `NULL` in some test cases; `GROUP BY` groups `NULL`s together.
