---
Difficulty: Easy
Date: 2025-07-29
---

# 1565. Unique Orders and Customers Per Month

Status: Not started
Difficulty: Easy
Category: Aggregate Function
Sub Category:
  - Group BY
Question Link: https://leetcode.com/problems/unique-orders-and-customers-per-month
**Description**

Table: `Orders`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    COUNT(order_id) AS order_count,
    COUNT(DISTINCT customer_id) AS customer_count
FROM Orders
WHERE invoice > 20
GROUP BY month;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
