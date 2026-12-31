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

## Step 1: Order candidates by experience and salary

```SQL
WITH OrderedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        -- Prioritize seniors first, then sort by salary
        CASE WHEN experience = 'Senior' THEN 0 ELSE 1 END AS priority,
        ROW_NUMBER() OVER (PARTITION BY experience ORDER BY salary) AS rank_within_exp
    FROM Candidates
    ORDER BY priority, salary
)
```

Explanation: We create a CTE that orders candidates by experience (seniors first) and then by salary (ascending). This setup will help us pick candidates in the correct order.

## Step 2: Calculate running sums and determine who gets hired

```SQL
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
```

Explanation: We separately rank seniors and juniors by salary, calculate running totals, and determine who gets hired based on the budget constraints.

## Step 3: Combine results and format output

```SQL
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

Explanation: Finally, we combine the IDs of hired seniors and juniors into a single result set.

## Solution

*Solution coming soon.*
