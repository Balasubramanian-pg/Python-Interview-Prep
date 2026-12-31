---
Difficulty: Hard
Date: 2025-07-29
---

# 2362. Generate the Invoice

Status: Not started
Difficulty: Hard
Category: CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/generate-the-invoice
**Description**

Table: `Products`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH InvoicePrices AS (
    SELECT
        p.invoice_id,
        SUM(p.quantity * pr.price) as total_price
    FROM Purchases p
    JOIN Products pr ON p.product_id = pr.product_id
    GROUP BY p.invoice_id
),
HighestInvoice AS (
    SELECT invoice_id
    FROM InvoicePrices
    ORDER BY total_price DESC, invoice_id ASC
    LIMIT 1
)
SELECT
    p.product_id,
    p.quantity,
    p.quantity * pr.price as price
FROM Purchases p
JOIN Products pr ON p.product_id = pr.product_id
JOIN HighestInvoice hi ON p.invoice_id = hi.invoice_id
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
