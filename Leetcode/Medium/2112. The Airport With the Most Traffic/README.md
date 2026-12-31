---
Difficulty: Medium
Date: 2025-07-29
---

# 2112. The Airport With the Most Traffic

## Problem Understanding

In plain English, we need to:

1. Count the total number of flights that each airport was involved in
2. This includes both departures from and arrivals to that airport
3. Find the airport(s) with the maximum count
4. Return the airport ID(s)

Let's build the solution incrementally:

## Step 1: Count departures for each airport

```SQL
SELECT departure_airport, SUM(flights_count) AS departures
FROM Flights
GROUP BY departure_airport;
```

Explanation: This query counts how many flights departed from each airport. We use SUM to add up the flights_count for each departure_airport.

## Step 2: Count arrivals for each airport

```SQL
SELECT arrival_airport, SUM(flights_count) AS arrivals
FROM Flights
GROUP BY arrival_airport;
```

Explanation: Similarly, this query counts how many flights arrived at each airport by summing the flights_count for each arrival_airport.

## Step 3: Combine departures and arrivals to get total traffic

```SQL
SELECT airport_id, SUM(flights) AS total_flights
FROM (
    SELECT departure_airport AS airport_id, flights_count AS flights
    FROM Flights
    UNION ALL
    SELECT arrival_airport AS airport_id, flights_count AS flights
    FROM Flights
) AS combined
GROUP BY airport_id;
```

Explanation: We use UNION ALL to combine departures and arrivals into a single dataset. Then we group by airport_id and sum the flights to get the total traffic for each airport.

## Step 4: Find the maximum traffic

```SQL
SELECT MAX(total_flights) AS max_traffic
FROM (
    SELECT airport_id, SUM(flights) AS total_flights
    FROM (
        SELECT departure_airport AS airport_id, flights_count AS flights
        FROM Flights
        UNION ALL
        SELECT arrival_airport AS airport_id, flights_count AS flights
        FROM Flights
    ) AS combined
    GROUP BY airport_id
) AS traffic;
```

Explanation: This builds on the previous query by finding the maximum total_flights value, which represents the busiest airport(s).

## Step 5: Get the airports with traffic equal to the maximum

```SQL
WITH traffic AS (
    SELECT airport_id, SUM(flights) AS total_flights
    FROM (
        SELECT departure_airport AS airport_id, flights_count AS flights
        FROM Flights
        UNION ALL
        SELECT arrival_airport AS airport_id, flights_count AS flights
        FROM Flights
    ) AS combined
    GROUP BY airport_id
)
SELECT airport_id
FROM traffic
WHERE total_flights = (SELECT MAX(total_flights) FROM traffic);
```

Explanation: Using a Common Table Expression (CTE) for clarity, we first calculate the total traffic for each airport. Then we filter to only include airports whose traffic equals the maximum traffic value.

## Solution

*Solution coming soon.*
