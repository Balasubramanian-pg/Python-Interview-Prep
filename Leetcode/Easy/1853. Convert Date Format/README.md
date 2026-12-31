---
Difficulty: Easy
Date: 2025-07-29
---

# 1853. Convert Date Format

## Problem Understanding

This problem asks us to convert date values from the `Days` table into a specific string format:

- "day_name, month_name day, year"
- Example: "Tuesday, April 12, 2022"

We need to use SQL date formatting functions to achieve this.

## Step 1: Understand how to format dates in SQL

```SQL
SELECT day
FROM Days
```

Explanation: First, let's understand what we're working with. We have a table with a date column that we need to reformat.

## Step 2: Apply date formatting functions

```SQL
SELECT DATE_FORMAT(day, '%W, %M %d, %Y') AS day
FROM Days
```

Explanation: We use the DATE_FORMAT function with specific format specifiers:

- %W: Weekday name in full (Sunday, Monday, etc.)
- %M: Month name in full (January, February, etc.)
- %d: Day of the month as a numeric value (01-31)
- %Y: Year as a 4-digit number

## Solution

*Solution coming soon.*
