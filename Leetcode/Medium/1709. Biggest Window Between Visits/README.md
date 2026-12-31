---
Difficulty: Medium
Date: 2025-07-29
---

# 1709. Biggest Window Between Visits

## Problem Summary

We need to find the largest window (in days) between consecutive visits for each user. For the last visit of each user, we need to calculate the window between that visit and January 1, 2021.

Let's build the solution incrementally:

### Step 1: Order visits by date for each user

```SQL
SELECT
    user_id,
    visit_date
FROM
    UserVisits
ORDER BY
    user_id,
    visit_date;
```

Explanation: This gives us the visits for each user in chronological order, but we need to find the next visit date for each entry.

### Step 2: Use the LEAD window function to get the next visit date

```SQL
SELECT
    user_id,
    visit_date,
    LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date) AS next_visit
FROM
    UserVisits;
```

Explanation: The LEAD function lets us access the following row's visit_date for each current row, within each user_id partition. The third parameter '2021-01-01' is the default value that will be used if there is no next row (i.e., for the last visit of each user).

### Step 3: Calculate the difference between consecutive visits

```SQL
SELECT
    user_id,
    visit_date,
    LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date) AS next_visit,
    DATEDIFF(
        LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date),
        visit_date
    ) AS days_between
FROM
    UserVisits;
```

Explanation: Now we use the DATEDIFF function to calculate the number of days between each visit and the next one. For the last visit of each user, it calculates the days between that visit and January 1, 2021.

### Step 4: Find the maximum window for each user

```SQL
WITH visit_windows AS (
    SELECT
        user_id,
        DATEDIFF(
            LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date),
            visit_date
        ) AS days_between
    FROM
        UserVisits
)
SELECT
    user_id,
    MAX(days_between) AS biggest_window
FROM
    visit_windows
GROUP BY
    user_id
ORDER BY
    user_id;
```

Explanation: We create a Common Table Expression (CTE) to calculate the days between consecutive visits for each user, then use the MAX function to find the biggest window for each user. The results are ordered by user_id as required.

## Solution

*Solution coming soon.*
