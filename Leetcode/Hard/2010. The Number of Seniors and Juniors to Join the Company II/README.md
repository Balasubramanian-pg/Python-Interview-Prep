---
Difficulty: Hard
Date: 2025-07-29
---

# 2010. The Number of Seniors and Juniors to Join the Company II

## Problem Understanding

This problem asks us to:

1. First hire seniors with the smallest salaries until we can't hire any more
2. Then use the remaining budget to hire juniors with the smallest salaries
3. Return the employee_ids of all hired candidates

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, `CASE WHEN` conditional logic, `UNION` to combine result sets, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH OrderedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        CASE WHEN experience = 'Senior' THEN 0 ELSE 1 END AS priority
    FROM Candidates
),
RankedSeniors AS (
    SELECT
        employee_id,
        salary,
        SUM(salary) OVER (ORDER BY salary ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM OrderedCandidates
    WHERE experience = 'Senior'
),
HiredSeniors AS (
    SELECT employee_id, salary
    FROM RankedSeniors
    WHERE running_total <= 70000
),
RemainingBudget AS (
    SELECT 70000 - COALESCE(SUM(salary), 0) AS budget
    FROM HiredSeniors
),
RankedJuniors AS (
    SELECT
        c.employee_id,
        c.salary,
        SUM(c.salary) OVER (ORDER BY c.salary ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM OrderedCandidates c
    WHERE c.experience = 'Junior'
),
HiredJuniors AS (
    SELECT rj.employee_id
    FROM RankedJuniors rj, RemainingBudget rb
    WHERE rj.running_total <= rb.budget
)
SELECT employee_id FROM HiredSeniors
UNION ALL
SELECT employee_id FROM HiredJuniors
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
