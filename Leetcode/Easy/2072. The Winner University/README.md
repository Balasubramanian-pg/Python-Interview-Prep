---
Difficulty: Easy
Date: 2025-07-29
---

# 2072. The Winner University

## Problem Understanding

In plain English, we need to:

1. Count the number of "excellent students" (scoring 90% or more) from each university
2. Compare the counts to determine the winner
3. Return "New York University" if they have more excellent students
4. Return "California University" if they have more excellent students
5. Return "No Winner" if both have the same number of excellent students

Let's build the solution incrementally:

## Step 1: Count excellent students from New York University

```SQL
SELECT COUNT(*) AS ny_excellent_count
FROM NewYork
WHERE score >= 90;
```

Explanation: This query counts how many students from New York University scored 90 or higher. We're using the WHERE clause to filter for only those students with excellent scores.

## Step 2: Count excellent students from California University

```SQL
SELECT COUNT(*) AS cal_excellent_count
FROM California
WHERE score >= 90;
```

Explanation: Similarly, this query counts how many students from California University scored 90 or higher.

## Step 3: Combine the counts into a single query using subqueries

```SQL
SELECT
    (SELECT COUNT(*) FROM NewYork WHERE score >= 90) AS ny_excellent_count,
    (SELECT COUNT(*) FROM California WHERE score >= 90) AS cal_excellent_count;
```

Explanation: We're using subqueries to get both counts in a single row. This makes it easier to compare them in the next step.

## Step 4: Add the CASE statement to determine the winner

```SQL
SELECT
    CASE
        WHEN (SELECT COUNT(*) FROM NewYork WHERE score >= 90) >
             (SELECT COUNT(*) FROM California WHERE score >= 90) THEN 'New York University'
        WHEN (SELECT COUNT(*) FROM NewYork WHERE score >= 90) <
             (SELECT COUNT(*) FROM California WHERE score >= 90) THEN 'California University'
        ELSE 'No Winner'
    END AS winner;
```

Explanation: We use a CASE statement to compare the counts and return the appropriate string based on which university has more excellent students. If they have the same number, we return "No Winner".

## Step 5: Optimize by using subqueries in FROM clause (Final Solution)

```SQL
SELECT
    CASE
        WHEN ny.excellent_count > cal.excellent_count THEN 'New York University'
        WHEN ny.excellent_count < cal.excellent_count THEN 'California University'
        ELSE 'No Winner'
    END AS winner
FROM
    (SELECT COUNT(*) AS excellent_count FROM NewYork WHERE score >= 90) AS ny,
    (SELECT COUNT(*) AS excellent_count FROM California WHERE score >= 90) AS cal;
```

Explanation: This is a more efficient version where we calculate the counts once in subqueries and then reference them in the CASE statement. The subqueries in the FROM clause create temporary tables that we can use in our main query.

## Solution

*Solution coming soon.*
