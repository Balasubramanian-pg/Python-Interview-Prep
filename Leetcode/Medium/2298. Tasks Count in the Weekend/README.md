---
Difficulty: Medium
Date: 2025-07-29
---

# 2298. Tasks Count in the Weekend

## Problem Understanding

This problem asks us to count tasks based on whether they were submitted on weekends (Saturday and Sunday) or working days (Monday through Friday). We need to:

1. Determine which day of the week each submission date falls on
2. Count tasks submitted on weekends
3. Count tasks submitted on working days

## Step 1: Find which day of the week each submission date is

```SQL
SELECT task_id, DAYOFWEEK(submit_date) AS day_of_week
FROM Tasks
```

Explanation: We use the DAYOFWEEK function to determine the day of the week for each submission date. In MySQL, DAYOFWEEK returns 1 for Sunday, 2 for Monday, and so on through 7 for Saturday.

## Step 2: Identify weekend vs working day submissions

```SQL
SELECT
    task_id,
    CASE
        WHEN DAYOFWEEK(submit_date) IN (1, 7) THEN 'weekend'
        ELSE 'working_day'
    END AS day_type
FROM Tasks
```

Explanation: We use a CASE statement to categorize each submission as either 'weekend' (when day_of_week is 1 or 7) or 'working_day' (for all other values).

## Step 3: Count tasks in each category

```SQL
SELECT
    SUM(CASE WHEN DAYOFWEEK(submit_date) IN (1, 7) THEN 1 ELSE 0 END) AS weekend_cnt,
    SUM(CASE WHEN DAYOFWEEK(submit_date) NOT IN (1, 7) THEN 1 ELSE 0 END) AS working_cnt
FROM Tasks
```

Explanation: We use SUM with CASE statements to count the number of tasks in each category. For weekend_cnt, we count tasks where day_of_week is 1 or 7. For working_cnt, we count tasks where day_of_week is not 1 or 7.

## Solution

*Solution coming soon.*
