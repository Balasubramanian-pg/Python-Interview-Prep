---
Difficulty: Easy
Date: 2025-07-29
---

# 2082. The Number of Rich Customers

## Problem Understanding

In plain English, we need to:

1. Count how many unique customers have at least one bill with an amount strictly greater than 500
2. Return this count as "rich_count"

Let's build the solution incrementally:

## Step 1: Filter bills greater than 500

```SQL
SELECT *
FROM Store
WHERE amount > 500;
```

Explanation: First, we filter the Store table to only include rows where the amount is strictly greater than 500. This gives us all bills that meet our criteria.

## Step 2: Extract unique customers from the filtered bills

```SQL
SELECT DISTINCT customer_id
FROM Store
WHERE amount > 500;
```

Explanation: We only want to count each customer once, regardless of how many bills over 500 they have. The DISTINCT keyword ensures we get each customer_id only once from our filtered results.

## Step 3: Count the number of unique customers

```SQL
SELECT COUNT(DISTINCT customer_id)
FROM Store
WHERE amount > 500;
```

Explanation: Now we're counting how many unique customer_id values appear in our filtered results. This gives us the number of customers who have at least one bill greater than 500.

## Step 4: Format the result with the required column name

```SQL
SELECT COUNT(DISTINCT customer_id) AS rich_count
FROM Store
WHERE amount > 500;
```

Explanation: We've added the AS clause to name our count result as "rich_count" as specified in the problem requirements.

## Solution

*Solution coming soon.*
