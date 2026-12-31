---
Difficulty: Medium
Date: 2025-07-29
---

# 3580. Find Consistently Improving Employees

## Problem

Find employees who have **at least 3 performance reviews** and whose **most recent 3 reviews** (by `review_date`) show **strictly increasing** ratings. Compute `improvement_score` as the latest rating minus the earliest rating among those last 3 reviews.

**Tables:**

- **`employees`**: `employee_id` (`int`, PK), `name` (`varchar`)
- **`performance_reviews`**: `review_id` (`int`, PK), `employee_id` (`int`), `review_date` (`date`), `rating` (`int`, 1–5)

**Output:**
Return `employee_id`, `name`, and `improvement_score`, ordered by `improvement_score DESC`, `name ASC`.

## Solution

### Approach

Number each employee's reviews from newest to oldest (`rn = 1, 2, 3`), pivot the last 3 ratings via conditional `MAX`, and keep strictly increasing sequences (`r3 < r2 < r1`).

### Reference SQL Solution

```sql
WITH Ranked AS (
    SELECT
        employee_id,
        rating,
        ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY review_date DESC) AS rn
    FROM performance_reviews
),
LastThree AS (
    SELECT
        employee_id,
        MAX(CASE WHEN rn = 1 THEN rating END) AS r1,
        MAX(CASE WHEN rn = 2 THEN rating END) AS r2,
        MAX(CASE WHEN rn = 3 THEN rating END) AS r3
    FROM Ranked
    WHERE rn <= 3
    GROUP BY employee_id
)
SELECT
    e.employee_id,
    e.name,
    (lt.r1 - lt.r3) AS improvement_score
FROM LastThree lt
JOIN employees e
  ON lt.employee_id = e.employee_id
WHERE lt.r3 IS NOT NULL
  AND lt.r3 < lt.r2
  AND lt.r2 < lt.r1
ORDER BY improvement_score DESC, e.name ASC;
```

### Edge Cases & Review Notes

- `lt.r3 IS NOT NULL` guarantees the employee has at least 3 reviews.
- Only **strictly** increasing ratings (`r3 < r2 < r1`) qualify.
