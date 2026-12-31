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
