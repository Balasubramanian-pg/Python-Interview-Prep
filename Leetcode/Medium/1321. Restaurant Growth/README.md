---
Difficulty: Medium
Date: 2025-07-29
---

# 1321. Restaurant Growth

## Problem

Compute the **7-day moving sum** and **7-day moving average** (current day plus the 6 preceding days) of customer spending, rounded to **2 decimal places**. Start from the 7th day of recorded visits.

**Table:**
- **`Customer`**: `customer_id` (`int`), `name` (`varchar`), `visited_on` (`date`), `amount` (`int`) — PK `(customer_id, visited_on)`

**Output:**
Return `visited_on`, `amount`, and `average_amount`, ordered by `visited_on ASC`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `ORDER BY` to match required output ordering.
