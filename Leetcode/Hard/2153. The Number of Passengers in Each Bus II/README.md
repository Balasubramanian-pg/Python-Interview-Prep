---
Difficulty: Hard
Date: 2025-07-29
---

# 2153. The Number of Passengers in Each Bus II

## Problem Understanding

In plain English, we need to:

1. Determine how many passengers each bus picks up, considering bus capacity
2. A passenger can use a bus if they arrived at or before the bus
3. A passenger can only use the earliest available bus after they arrive
4. If more passengers are waiting than the bus capacity, only the earliest arriving passengers (up to capacity) will get on
5. Return the count of passengers per bus, sorted by bus_id

This is more complex than the previous problem because we need to handle bus capacity limits.

Let's build the solution incrementally:

## Step 1: Order passengers and buses by arrival time

First, we need to establish the order of arrivals for both buses and passengers:

```SQL
WITH OrderedBuses AS (
    SELECT
        bus_id,
        arrival_time,
        capacity,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS bus_order
    FROM Buses
),
OrderedPassengers AS (
    SELECT
        passenger_id,
        arrival_time,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS passenger_order
    FROM Passengers
)
```

Explanation: We create two temporary tables with arrival order information. This helps us track the sequence of arrivals.

## Step 2: Determine which passengers are waiting for each bus

We need to identify all passengers who are waiting at the station when a bus arrives:

```SQL
WITH OrderedBuses AS (
    SELECT
        bus_id,
        arrival_time,
        capacity,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS bus_order
    FROM Buses
),
OrderedPassengers AS (
    SELECT
        passenger_id,
        arrival_time,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS passenger_order
    FROM Passengers
),
WaitingPassengers AS (
    SELECT
        b.bus_id,
        b.arrival_time AS bus_arrival,
        b.capacity,
        p.passenger_id,
        p.arrival_time AS passenger_arrival,
        p.passenger_order
    FROM OrderedBuses b
    JOIN OrderedPassengers p ON p.arrival_time <= b.arrival_time
)
```

Explanation: This joins the passengers with buses where passengers arrived at or before the bus.

## Step 3: Track which passengers have already boarded previous buses

```SQL
WITH OrderedBuses AS (
    SELECT
        bus_id,
        arrival_time,
        capacity,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS bus_order
    FROM Buses
),
OrderedPassengers AS (
    SELECT
        passenger_id,
        arrival_time,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS passenger_order
    FROM Passengers
),
BusPassengerEligibility AS (
    SELECT
        b.bus_id,
        b.bus_order,
        b.arrival_time AS bus_arrival,
        b.capacity,
        p.passenger_id,
        p.arrival_time AS passenger_arrival,
        p.passenger_order,
        ROW_NUMBER() OVER (
            PARTITION BY p.passenger_id
            ORDER BY b.arrival_time
        ) AS passenger_bus_priority
    FROM OrderedBuses b
    JOIN OrderedPassengers p ON p.arrival_time <= b.arrival_time
)
```

Explanation: For each passenger, we rank the buses they could potentially board based on arrival time. The first bus (passenger_bus_priority = 1) is the one they would actually use.

## Step 4: Apply capacity constraints and count passengers per bus

```SQL
WITH OrderedBuses AS (
    SELECT
        bus_id,
        arrival_time,
        capacity,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS bus_order
    FROM Buses
),
OrderedPassengers AS (
    SELECT
        passenger_id,
        arrival_time,
        ROW_NUMBER() OVER (ORDER BY arrival_time) AS passenger_order
    FROM Passengers
),
BusPassengerEligibility AS (
    SELECT
        b.bus_id,
        b.bus_order,
        b.arrival_time AS bus_arrival,
        b.capacity,
        p.passenger_id,
        p.arrival_time AS passenger_arrival,
        p.passenger_order,
        ROW_NUMBER() OVER (
            PARTITION BY p.passenger_id
            ORDER BY b.arrival_time
        ) AS passenger_bus_priority
    FROM OrderedBuses b
    JOIN OrderedPassengers p ON p.arrival_time <= b.arrival_time
),
PassengerAssignments AS (
    SELECT
        bus_id,
        passenger_id
    FROM BusPassengerEligibility
    WHERE passenger_bus_priority = 1
),
RemainingCapacity AS (
    SELECT
        b.bus_id,
        b.bus_order,
        b.capacity,
        COUNT(pa.passenger_id) AS passengers_available,
        b.capacity - COALESCE(LAG(COUNT(pa.passenger_id)) OVER (ORDER BY b.bus_order), 0) AS remaining_capacity
    FROM OrderedBuses b
    LEFT JOIN PassengerAssignments pa ON b.bus_id = pa.bus_id
    GROUP BY b.bus_id, b.bus_order, b.capacity
)
```

Explanation: Here we're trying to calculate how many passengers are available for each bus and how much capacity remains.

## Solution

*Solution coming soon.*
