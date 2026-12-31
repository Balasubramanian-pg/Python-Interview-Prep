---
Difficulty: Medium
Date: 2025-07-29
---

# 1811. Find Interview Candidates

## Problem Understanding

The problem requires finding all "interview candidates" based on two conditions:

1. Users who won any medal (gold, silver, or bronze) in at least 3 consecutive contests
2. Users who won the gold medal in at least 3 different contests (not necessarily consecutive)

We need to query the `name` and `mail` of these users from the `Users` table.

Let's break this down into steps:

## Step 1: Start with a basic query structure

```SQL
SELECT name, mail
FROM Users
WHERE user_id IN (
    -- We'll build this subquery to find the qualifying user_ids
);
```

Explanation: We're setting up a basic query to select the name and mail from the Users table. We'll filter to include only users whose user_id appears in our subquery (which we'll develop next).

## Step 2: Identify users who won gold medals in at least 3 different contests

```SQL
SELECT name, mail
FROM Users
WHERE user_id IN (
    SELECT gold_medal
    FROM Contests
    GROUP BY gold_medal
    HAVING COUNT(*) >= 3
);
```

Explanation: This subquery counts how many times each user appears in the gold_medal column across all contests. The HAVING clause filters to keep only users who won gold at least 3 times.

## Step 3: Prepare to identify users who won any medal in 3 consecutive contests

We need to find users who won any medal in three consecutive contests. This is more complex because we need to:

1. Convert the medal columns into rows
2. Check for consecutive contest participation

Let's first create a unified view of all medals:

```SQL
SELECT name, mail
FROM Users
WHERE user_id IN (
    SELECT gold_medal
    FROM Contests
    GROUP BY gold_medal
    HAVING COUNT(*) >= 3

    UNION

    -- Next we'll add the query for consecutive medals
);
```

Explanation: We're using UNION to combine our first condition (3+ gold medals) with our second condition (which we'll build next).

## Step 4: Create a query to find users with any medal in consecutive contests

```SQL
SELECT name, mail
FROM Users
WHERE user_id IN (
    SELECT gold_medal
    FROM Contests
    GROUP BY gold_medal
    HAVING COUNT(*) >= 3

    UNION

    SELECT user_id
    FROM (
        SELECT contest_id, gold_medal AS user_id FROM Contests
        UNION ALL
        SELECT contest_id, silver_medal AS user_id FROM Contests
        UNION ALL
        SELECT contest_id, bronze_medal AS user_id FROM Contests
    ) AS medals
    -- We'll add logic to check for consecutive contests next
);
```

Explanation: We've created a unified view of all medals by combining gold, silver, and bronze medals into a single column. This gives us a row for each (contest_id, user_id) combination where the user won any medal.

## Step 5: Add logic to check for consecutive contests

To find consecutive contests, we'll use window functions:

```SQL
SELECT name, mail
FROM Users
WHERE user_id IN (
    SELECT gold_medal
    FROM Contests
    GROUP BY gold_medal
    HAVING COUNT(*) >= 3

    UNION

    SELECT user_id
    FROM (
        SELECT
            user_id,
            contest_id,
            contest_id - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY contest_id) AS grp
        FROM (
            SELECT contest_id, gold_medal AS user_id FROM Contests
            UNION ALL
            SELECT contest_id, silver_medal AS user_id FROM Contests
            UNION ALL
            SELECT contest_id, bronze_medal AS user_id FROM Contests
        ) AS medals
    ) AS consecutive_check
    GROUP BY user_id, grp
    HAVING COUNT(*) >= 3
);
```

Explanation: The key insight here is that consecutive contests have consecutive IDs. By subtracting a row number from the contest_id, we create a grouping value that will be the same for consecutive contests. Then we count how many contests are in each group and check if any group has 3 or more contests.

## Solution

*Solution coming soon.*
