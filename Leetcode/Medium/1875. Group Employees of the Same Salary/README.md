---
Difficulty: Medium
Date: 2025-07-29
---

# 1875. Group Employees of the Same Salary

## Problem Understanding

This problem asks us to:

1. Group employees into teams where all team members have the same salary
2. Teams must have at least 2 employees
3. All employees with the same salary must be in the same team
4. Employees with unique salaries are not assigned to teams
5. Team IDs are based on the rank of team salaries (lowest salary = team_id 1)
6. Return the result ordered by team_id, then employee_id

Let's break this down into steps:

## Step 1: Find salaries that appear more than once

```SQL
SELECT salary
FROM Employees
GROUP BY salary
HAVING COUNT(*) >= 2
```

Explanation: This query identifies salaries that appear at least twice in the Employees table. According to the problem, employees are only assigned to teams if there are at least 2 employees with the same salary.

## Step 2: Rank these qualifying salaries

```SQL
SELECT salary,
       DENSE_RANK() OVER (ORDER BY salary) AS team_id
FROM Employees
GROUP BY salary
HAVING COUNT(*) >= 2
```

Explanation: We use DENSE_RANK() to assign ranks to the qualifying salaries in ascending order. The lowest salary gets team_id = 1, the next lowest gets team_id = 2, and so on. We use DENSE_RANK() rather than RANK() to ensure there are no gaps in the team_id sequence.

## Step 3: Join with the original table to get employee details with team_id

```SQL
WITH TeamSalaries AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary) AS team_id
    FROM Employees
    GROUP BY salary
    HAVING COUNT(*) >= 2
)
SELECT e.employee_id, e.name, e.salary, t.team_id
FROM Employees e
JOIN TeamSalaries t ON e.salary = t.salary
ORDER BY t.team_id, e.employee_id
```

Explanation: We create a CTE (Common Table Expression) named TeamSalaries that contains the ranked salaries. Then we join this with the original Employees table to get the employee details along with their team_id. We order the results first by team_id and then by employee_id as required.

## Solution

*Solution coming soon.*
