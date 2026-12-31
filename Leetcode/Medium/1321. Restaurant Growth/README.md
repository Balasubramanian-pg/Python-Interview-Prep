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

### Reference SQL Solution

```sql
WITH DailyTotals AS (
    SELECT
        visited_on,
        SUM(amount) AS daily_amount
    FROM
        Customer
    GROUP BY
        visited_on
),
MovingAverages AS (
    SELECT
        a.visited_on,
        SUM(b.daily_amount) AS amount,
        ROUND(SUM(b.daily_amount) / 7, 2) AS average_amount
    FROM
        DailyTotals a
    JOIN
        DailyTotals b ON DATEDIFF(a.visited_on, b.visited_on) BETWEEN 0 AND 6
    GROUP BY
        a.visited_on
    HAVING
        COUNT(b.visited_on) = 7
)
SELECT
    visited_on,
    amount,
    average_amount
FROM
    MovingAverages
ORDER BY
    visited_on;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
