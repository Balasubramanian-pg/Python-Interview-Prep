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
