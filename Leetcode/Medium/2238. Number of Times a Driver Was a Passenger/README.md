---
Difficulty: Medium
Date: 2025-07-29
---

# 2238. Number of Times a Driver Was a Passenger

## Problem Understanding

This problem asks us to find each driver and count how many times they were a passenger in other rides. We need to:

1. Identify all unique drivers
2. Count how many times each driver appears as a passenger
3. Return each driver with their passenger count

## Step 1: Start with finding all unique drivers

```SQL
SELECT DISTINCT driver_id
FROM Rides
```

Explanation: We begin by identifying all the unique drivers in the Rides table. This ensures we include all drivers in our result.

## Step 2: Count how many times each driver was a passenger

```SQL
SELECT driver_id, COUNT(ride_id) AS cnt
FROM Rides
WHERE passenger_id = driver_id
GROUP BY driver_id
```

Explanation: This attempt won't work correctly. We need to look at all records where the driver_id appears as a passenger_id in other rides, not in the same ride (the problem notes that driver_id != passenger_id).

## Step 3: Refactor our approach using a LEFT JOIN

```SQL
SELECT DISTINCT r1.driver_id,
       COUNT(r2.ride_id) AS cnt
FROM Rides r1
LEFT JOIN Rides r2 ON r1.driver_id = r2.passenger_id
GROUP BY r1.driver_id
```

Explanation: We use a LEFT JOIN to join the Rides table with itself. For each driver, we join with all rides where that driver is a passenger. The LEFT JOIN ensures we include drivers who were never passengers.

## Step 4: Fix the counting to avoid NULL values

```SQL
SELECT DISTINCT r1.driver_id,
       COUNT(r2.ride_id) AS cnt
FROM Rides r1
LEFT JOIN Rides r2 ON r1.driver_id = r2.passenger_id
GROUP BY r1.driver_id
```

Explanation: When we use COUNT with a LEFT JOIN, NULL values (from drivers who were never passengers) are automatically excluded from the count. This gives us the correct result.

## Solution

*Solution coming soon.*
