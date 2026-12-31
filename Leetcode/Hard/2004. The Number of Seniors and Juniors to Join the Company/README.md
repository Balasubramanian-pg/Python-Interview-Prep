---
Difficulty: Hard
Date: 2025-07-29
---

# 2004. The Number of Seniors and Juniors to Join the Company

## Problem Understanding

This problem asks us to:

1. Hire the maximum number of seniors first, within a $70,000 budget
2. Use the remaining budget to hire the maximum number of juniors
3. Report the number of seniors and juniors hired

Let's build the solution incrementally.

## Step 1: Sort candidates by experience priority and salary

```SQL
WITH RankedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        -- Seniors first, then sort by salary (ascending to maximize count)
        ROW_NUMBER() OVER (PARTITION BY experience ORDER BY salary) AS rank_within_exp
    FROM Candidates
)
```

Explanation: First, we rank the candidates within each experience level by salary (ascending). This helps us pick the lowest-paid candidates first to maximize the number we can hire.

## Step 2: Calculate running sums for seniors

```SQL
WITH RankedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        ROW_NUMBER() OVER (PARTITION BY experience ORDER BY salary) AS rank_within_exp
    FROM Candidates
),
SeniorHires AS (
    SELECT
        employee_id,
        experience,
        salary,
        rank_within_exp,
        SUM(salary) OVER (ORDER BY rank_within_exp ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM RankedCandidates
    WHERE experience = 'Senior'
),
MaxSeniors AS (
    SELECT COUNT(*) AS senior_count, COALESCE(MAX(running_total), 0) AS senior_budget
    FROM SeniorHires
    WHERE running_total <= 70000
)
```

Explanation: We calculate a running sum of salaries for seniors in increasing order. Then we count how many seniors we can hire while staying within the $70,000 budget.

## Step 3: Calculate juniors with remaining budget

```SQL
WITH RankedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        ROW_NUMBER() OVER (PARTITION BY experience ORDER BY salary) AS rank_within_exp
    FROM Candidates
),
SeniorHires AS (
    SELECT
        employee_id,
        experience,
        salary,
        rank_within_exp,
        SUM(salary) OVER (ORDER BY rank_within_exp ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM RankedCandidates
    WHERE experience = 'Senior'
),
MaxSeniors AS (
    SELECT COUNT(*) AS senior_count, COALESCE(MAX(running_total), 0) AS senior_budget
    FROM SeniorHires
    WHERE running_total <= 70000
),
JuniorHires AS (
    SELECT
        employee_id,
        experience,
        salary,
        rank_within_exp,
        SUM(salary) OVER (ORDER BY rank_within_exp ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM RankedCandidates
    WHERE experience = 'Junior'
),
MaxJuniors AS (
    SELECT COUNT(*) AS junior_count
    FROM JuniorHires j, MaxSeniors s
    WHERE j.running_total <= 70000 - s.senior_budget
)
```

Explanation: Using the remaining budget (total budget - senior budget), we calculate how many juniors we can hire, again using a running sum.

## Step 4: Format the output

```SQL
WITH RankedCandidates AS (
    SELECT
        employee_id,
        experience,
        salary,
        ROW_NUMBER() OVER (PARTITION BY experience ORDER BY salary) AS rank_within_exp
    FROM Candidates
),
SeniorHires AS (
    SELECT
        employee_id,
        experience,
        salary,
        rank_within_exp,
        SUM(salary) OVER (ORDER BY rank_within_exp ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM RankedCandidates
    WHERE experience = 'Senior'
),
MaxSeniors AS (
    SELECT COUNT(*) AS senior_count, COALESCE(MAX(running_total), 0) AS senior_budget
    FROM SeniorHires
    WHERE running_total <= 70000
),
JuniorHires AS (
    SELECT
        employee_id,
        experience,
        salary,
        rank_within_exp,
        SUM(salary) OVER (ORDER BY rank_within_exp ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
    FROM RankedCandidates
    WHERE experience = 'Junior'
),
MaxJuniors AS (
    SELECT COUNT(*) AS junior_count
    FROM JuniorHires j, MaxSeniors s
    WHERE j.running_total <= 70000 - s.senior_budget
)
SELECT 'Senior' AS experience, senior_count AS accepted_candidates FROM MaxSeniors
UNION ALL
SELECT 'Junior' AS experience, junior_count AS accepted_candidates FROM MaxJuniors
```

Explanation: Finally, we format the output to show the count of seniors and juniors hired according to the specified format.

## Solution

*Solution coming soon.*
