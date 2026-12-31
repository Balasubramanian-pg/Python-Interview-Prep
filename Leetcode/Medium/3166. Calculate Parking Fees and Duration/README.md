---
Difficulty: Medium
Date: 2025-07-29
---

# 3166. Calculate Parking Fees and Duration

Status: Not started
Difficulty: Intermediate
Pattern Group: Time Intelligence Questions
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/calculate-parking-fees-and-duration
**Description**

Table: `ParkingTransactions`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CarHours AS (
    SELECT
        car_id,
        lot_id,
        SUM(TIMESTAMPDIFF(HOUR, entry_time, exit_time) +
               (TIMESTAMPDIFF(MINUTE, entry_time, exit_time) % 60) / 60.0) AS hours_in_lot
    FROM
        ParkingTransactions
    GROUP BY
        car_id, lot_id
),
RankedLots AS (
    SELECT
        car_id,
        lot_id,
        hours_in_lot,
        RANK() OVER (PARTITION BY car_id ORDER BY hours_in_lot DESC) AS lot_rank
    FROM
        CarHours
)
SELECT
    r.car_id,
    SUM(p.fee_paid) AS total_fee_paid,
    ROUND(SUM(p.fee_paid) / SUM(TIMESTAMPDIFF(HOUR, p.entry_time, p.exit_time) +
                   (TIMESTAMPDIFF(MINUTE, p.entry_time, p.exit_time) % 60) / 60.0), 2) AS avg_hourly_fee,
    r.most_time_lot
FROM
    ParkingTransactions p
JOIN (
    SELECT
        car_id,
        lot_id AS most_time_lot
    FROM
        RankedLots
    WHERE
        lot_rank = 1
) r ON p.car_id = r.car_id
GROUP BY
    p.car_id, r.most_time_lot
ORDER BY
    p.car_id;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
