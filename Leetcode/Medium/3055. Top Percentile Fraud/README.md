---
Difficulty: Medium
Date: 2025-07-29
---

# 3055. Top Percentile Fraud

Status: Not started
Difficulty: Intermediate
Category: NTILE
Sub Category:
  - CTE
Question Link: https://leetcode.com/problems/top-percentile-fraud
**Description**

Table: `Fraud`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RankedFraud AS (
  SELECT
    policy_id,
    state,
    fraud_score,
    PERCENT_RANK() OVER (
      PARTITION BY state
      ORDER BY fraud_score DESC
    ) AS fraud_percentile
  FROM Fraud
)
SELECT
  policy_id,
  state,
  fraud_score
FROM RankedFraud
WHERE fraud_percentile <= 0.05
ORDER BY state ASC, fraud_score DESC, policy_id ASC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
