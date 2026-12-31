---
Difficulty: Medium
Date: 2025-07-29
---

# 1501. Countries You Can Safely Invest In

## Write your MySQL query statement below
SELECT country
FROM
    (
        SELECT c.name AS country, AVG(duration) AS duration
        FROM
            Person
            JOIN Calls ON id IN(caller_id, callee_id)
            JOIN Country AS c ON LEFT(phone_number, 3) = country_code
        GROUP BY 1
    ) AS t
WHERE duration > (SELECT AVG(duration) FROM Calls);

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH CountryCalls AS (
    -- Join calls with persons and double-count each call
    -- since both caller and callee are considered for country stats
    SELECT
        c.name AS country,
        ca.duration
    FROM
        Calls ca
    JOIN
        Person p ON p.id IN (ca.caller_id, ca.callee_id)
    JOIN
        Country c ON LEFT(p.phone_number, 3) = c.country_code
),
CountryAverages AS (
    -- Calculate average duration per country
    SELECT
        country,
        AVG(duration) AS avg_duration
    FROM
        CountryCalls
    GROUP BY
        country
)
-- Select countries with above-global-average call duration
SELECT
    country
FROM
    CountryAverages
WHERE
    avg_duration > (SELECT AVG(duration) FROM Calls);
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
